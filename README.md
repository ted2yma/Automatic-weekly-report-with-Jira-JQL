# 關於「每週自動化工作報表」

## 目標
每週五早上自動生成一份本週工作進度報告，將需匯報的數據和資訊整理成一份簡短的報表，讓開發人員更快的完成週報，免去手動JQL查詢和數據整理的麻煩。

## 實現步驟
1. 利用Microsoft Power Automate 建立一個自動化流程，設定每週五早上8點觸發。
2. 在流程中使用Jira API查詢本週的工作進度數據
3. Power Automate將查詢到的數據整理成一份簡短的報表，並利用Teams發送給開發人員或特定頻道。

## 實現方法

### 使用 Microsoft Power Automate 設定每週自動觸發
1. 在Microsoft Power Automate的Create頁面中新增一個flow
2. 新增後在「Add a trigger」中搜尋Recurrence
![recurrence flow](./Screenshot%202026-03-24%20at%2017.25.32.png)
3. 按進Recurrence後，參考下圖設定想要的觸發時間
![recurrence setting](./Screenshot%202026-03-24%20at%2017.29.04.png)

### PA中各種實用actions
1. HTTP action - 用於呼叫各種API，像是Jira API來獲取數據
2. Data Operations / Parse JSON - 近似於res.json()，將response.body轉換成JSON格式，方便後續使用
3. Data Operations / Select - 用於從JSON數據中選取特定的欄位，類似於map()，可以用於把Jira回來的複雜格式轉成自己想要的格式
4. Data Operations / Filter array - 近似於filter()，用於從array中篩選出想要的數據，如：equal(item()['status'], 'Done')，可以用來篩選出狀態為Done的issue
5. Data Operations / Compose - 他比較抽象，基本上在Inputs裡寫入函式就可以得到想要的結果，像是要知道array.length就可以寫length(body('select_array'))，就會得到select_array裡有幾筆資料
6. Data Operations / Create HTML table - 用於把array轉成HTML table格式，這樣就可以直接在Teams裡面以表格的形式呈現數據
7. Microsoft Teams / Post message in a chat or channel - 用於在Teams裡面發送訊息，可以選擇發送到特定頻道或是特定人，並且可以在訊息裡面加入HTML table來呈現數據

### 誠心建議
1. 請務必大量使用claude/Gemini來輔助你完成開發，他說的功能在那裡或許會有誤，但他給我的流程建議或方法大概都是對的，尤其提供的formula或函式特別好用，可以幫你省下很多時間去查找PA裡面各種函式的用法
2. 思考或捋JQL時可以先在Jira的filter裡各種測試，JQL也可以問claude/Gemini，內建的AI不太聰明，但糾正syntax錯誤還是可以的，做完測試後也務必用Postman先把data打出來看看，因為PA需要定義data格式，在Postman的資料可以貼到PA的Parse JSON裡面，他會自動幫你定義好schema，這樣就可以直接在PA裡面使用這些數據了

### JQL使用教學
1. 他跟SQL很像，基本上是用來從Jira的資料庫裡面查詢你想要的issue，語法也很類似SQL
2. 各種語法：
   - project = "{project name}" - 查詢特定專案的issue，如：NPR
   - status = "{status name}" - 查詢特定狀態的issue，如：LAB測試中
   - "Engineer[User Picker (single user)]" = "{user name}" - 查詢特定負責人的issue，如：@{你的名字}
   - 承上可以 = currentUser()，這樣就會自動帶入目前登入的使用者
   - updated >= startOfWeek() - 查詢本週有更新的issue
   - (workType = Issues OR workType = Sub-tasks) 可以找到Q單
   - 尋找開發或維運kanban需要使用filter = {filter id}才找得到，可以去board settings -> Board filter -> Edit Filter Query會另開分頁，在網址列的filter=後面就是filter id
   - status還有高級用法，如：CHANGED FROM "To Do" TO "In Progress" DURING (startOfWeek(), endOfWeek())，可以找到本週從To Do變成In Progress的issue，FROM "To Do"可以換成("To Do", "LAB測試中")，這樣就可以找到從To Do或LAB測試中變成In Progress的issue
   - **其他需要的語法想問可以問claude/Gemini或是再問我**
3. 記得申請API token，不能PA或Postman做不了request
   - 頭像 -> Account settings -> Security -> Create and manage API tokens -> Create API token
4. Postman測試JQL
``` bash
curl POST https://{your-domain}.atlassian.net/rest/api/3/search/jql \
    -H "Content-Type: application/json" \
    -H "Authorization: {your API token}" \
    -d {data} \
```
   - Authorization的格式是base64編碼的{email:API token}，可以在瀏覽器用btoa()來編碼，例如：btoa("scarlett.johansson@104.com.tw:gfy48fyt7458ghueig7548")。
   - data的格式如下，JQL的部分就是你在Jira filter裡面測試成功的JQL語法，fields可以選擇你想要的欄位，這樣就不會回來一大堆你用不到的資料了
``` json
{
    "jql": "project = NPR AND status = \"LAB測試中\" AND \"Engineer[User Picker (single user)]\" = currentUser() AND updated >= startOfWeek()",
    "fields": ["summary", "status", "assignee", "updated"],
    "maxResults": 100
}
```
5. 在PA裡使用HTTP，Method選POST，URI填入https://{your-domain}.atlassian.net/rest/api/3/search/jql，Headers裡面Content-Type選application/json，Body填入上面的data，最下方的Authentication選Basic，Username填入你的email，Password填入API token的值，這樣就可以成功呼叫Jira API了
![http action setting](./Screenshot%202026-03-25%20at%2009.59.57.png)
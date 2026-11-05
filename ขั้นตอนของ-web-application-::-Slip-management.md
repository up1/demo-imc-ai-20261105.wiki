# ขั้นตอนของ web application :: Slip management

## ตัวอย่างของ project
* https://github.com/up1/demo-imc-ai-20261105/tree/main/demo-web

## Tools
* VSCode + Github Copilot Chat
* [NodeJS](https://nodejs.org/en)

Check nodejs
```
node -v
```

## ขั้นตอนการสร้าง

### 1. สร้าง folder req สำหรับเก็บ requirement
* Mockup UI => code.html
  * Use [Google Stitch](https://stitch.withgoogle.com/)
* flow01.md => requirement

ไฟล์ flow01.md
```
# Flow :: user upload file and read data from file

## System flow
1. User choose file from local computer or drag and drop file to dropzone
   * Only accept image file (png, jpg, jpeg) and max size 5MB
2. System preview image + name in web
3. Upload file to server
4. Server read data from file by use Anthropic API (https://platform.claude.com/docs/en/build-with-claude/working-with-messages)
    * use png base64 to send to API
    * response with JSON data (shop_name, and total amount/price)
    * Rate limit call to Anthropic API = 100 request per hour (memory-based)
5. Show data in web (shop_name, and total amount/price)
```

### 2. สร้่าง Agent Skills ชื่อ `web-developer` ใน Github Copilot Chat
* ./.github/skills/web-developer/SKILL.md
```
---
name: web-developer
description: Web developer skill is a skill that allows you to create web applications using various technologies and frameworks. It involves designing, developing, testing, and deploying web applications that meet the requirements and specifications of the users.
---

## Workflow of web developer
1. Analyze the requirements and specifications of the web application.
   1.1 Mockup User Interface (UI) and User Experience (UX) designs from folder `@req`
2. Implement web ui follow from technologies stack and project structure and best practices.
   2.1 Design ui components from mockup ui and implement them in the project structure.
   2.2 Create plan and work-brekdown before implement the ui components.
3. Test the web application to ensure it meets the requirements and specifications.
   3.1 Test UI web application
   3.2 Check layout, theme, colors of the web application with mockup ui in html file with playwright-mcp.
   3.2 If test failed, go back to step 2 and fix the issues.


## Technologies stack
1. NodeJS 21+
2. Web framework with ExpressJS 5+ https://expressjs.com/
3. HTML template with EJS 3+ https://ejs.co/

```

### 3. สร้าง folder web สำหรับเก็บ code ของระบบงาน

ทำการ initial project ดังนี้
```
cd web
npm i express ejs
```

### 4. ทำการสร้างระบบงานด้วย  `web-developer` skill
```
/web-developer
```

ถ้า UI ไม่ตรงตาม Mockup UI ให้ทำการแก้ไขด้วย
* ติดตั้ง [Playwright MCP](https://playwright.dev/docs/getting-started-mcp)

ทำการสร้างใหม่ด้วย prompt เดิม
```
/web-developer
```

และตรวจสอบ UI ด้วย
```
/web-developer check user interface of web with mockup ui in file @req/code.html
```

### 5. Run web app

Windows
```
$cd web
$set ANTHROPIC_API_KEY=xxxx
$npm start
```

MacOS
```
$cd web
$export ANTHROPIC_API_KEY=xxxx
$npm start
```
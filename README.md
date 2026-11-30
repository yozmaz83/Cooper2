# COOPER — Cloudflare Worker + D1

Этот проект нельзя публиковать через **Workers & Pages → Upload and deploy** как набор статических файлов: он содержит серверный Worker и требует базу Cloudflare D1.

## Файлы
- `worker.js` — сервер и API; HTML уже встроен внутрь Worker.
- `index.html` — отдельная копия страницы для редактирования.
- `wrangler.toml` — настройки Worker и привязка D1.
- `package.json` — команды запуска и публикации.

## Перед публикацией
1. Создайте D1 database с именем `cooper-db` в Cloudflare.
2. Скопируйте Database ID.
3. В `wrangler.toml` замените `PASTE_D1_DATABASE_ID_HERE` на настоящий ID.
4. Установите Node.js на компьютере и в папке проекта выполните:
   `npm install`
5. Авторизуйтесь:
   `npx wrangler login`
6. Задайте секрет администратора:
   `npx wrangler secret put ADMIN_KEY`
7. Опубликуйте:
   `npm run deploy`

Для локального запуска используйте `npm run dev`.

## Важно
- Не отправляйте никому `ADMIN_KEY` и не публикуйте его в GitHub.
- Само создание ZIP-файла не публикует сайт.
- `index.html` и HTML внутри `worker.js` сейчас являются отдельными копиями. Если менять дизайн, нужно синхронизировать встроенный HTML в Worker.

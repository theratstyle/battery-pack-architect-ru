# Публикация на GitHub

Репозиторий уже инициализирован: ветка `main`, первый коммит готов.
Осталось создать пустой репозиторий на GitHub и отправить туда код.

## 1. Создайте репозиторий

На GitHub: **New repository**.

- Имя: `battery-pack-architect-ru`
- Public
- **Не** добавляйте README, .gitignore и лицензию — они уже есть
- Create repository

## 2. Отправьте код

Сначала проверьте автора коммита. Сейчас он записан как `cartel`.
Если ваш GitHub-аккаунт другой:

```bash
git config user.name "Ваше Имя"
git config user.email "ваш@email"
git commit --amend --reset-author --no-edit
```

Из папки проекта:

```bash
git remote add origin https://github.com/<ваш-username>/battery-pack-architect-ru.git
git branch -M main
git push -u origin main
```

Если Git ещё не установлен: <https://git-scm.com/download/win>.

## 3. Оформите репозиторий

**About:**

> 3D-конструктор и симулятор аккумуляторных сборок: S/P, раскладка, шины,
> BMS, просадка, нагрев, КПД и экспорт STL. Русский интерфейс, один HTML-файл,
> работает офлайн.

**Topics:**

```text
3d battery battery-pack 18650 21700 lifepo4 simulator threejs
javascript single-file offline russian diy bms stl-export engineering-tool
glassmorphism
```

## 4. GitHub Pages

**Settings → Pages → Build and deployment**

- Source: **Deploy from a branch**
- Branch: `main`
- Folder: `/ (root)`
- Save

Через минуту приложение откроется по адресу:

```text
https://<ваш-username>.github.io/battery-pack-architect-ru/
```

Сборка не нужна: `index.html` самодостаточен, Three.js встроен в файл.

## 5. Проверка перед публикацией

- [x] `index.html` — один файл, без внешних запросов
- [x] `LICENSE.txt` — GNU GPL v3
- [x] README с описанием, возможностями и скриншотами
- [x] Указано авторство Battery Pack Architect © Luke Formosa
- [x] Нет токенов, паролей, локальных путей и внешних коммерческих ссылок
- [x] Скриншоты в `screenshots/` на месте

## Обновление

```bash
git add .
git commit -m "Describe your change"
git push
```

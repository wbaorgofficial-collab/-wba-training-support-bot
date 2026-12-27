# WBA Business Academy — Telegram AI Support Bot

A starter Telegram support bot for WBA Business Academy. It supports Myanmar and English replies, course listing, registration guidance, AI answers, and a basic Telegram-admin handover.

## Included courses
- Business Management
- Human Resource Management
- Marketing Management
- Japanese Language
- Chinese Language
- English Language

The bot intentionally does **not** invent fees, schedules, durations, payment details, or enrollment status. Add confirmed information to `SYSTEM_PROMPT` in `bot.py` before using those features.

## Deploy to Render (iPhone-friendly via browser)
1. Upload these project files to a **Private** GitHub repository.
2. In Render, create **New + → Web Service** and connect that repository.
3. Runtime: Python. Build command: `pip install -r requirements.txt`.
4. Start command: `uvicorn bot:app --host 0.0.0.0 --port $PORT`.
5. Add environment variables:
   - `BOT_TOKEN`: token from BotFather
   - `OPENAI_API_KEY`: your OpenAI API key
   - `ADMIN_CHAT_ID`: numeric Telegram chat ID of the admin (optional during initial test)
   - `WEBHOOK_SECRET`: long random secret (letters/numbers; keep private)
   - `PUBLIC_BASE_URL`: Render service URL, e.g. `https://your-name.onrender.com` (no trailing slash)
   - `OPENAI_MODEL`: `gpt-4.1-mini` (or a model available to your API account)
6. Deploy. Open the Render service URL; it should show `{"status":"ok"...}`.
7. Open your Telegram bot and send `/start`.

## Admin handover
Set `ADMIN_CHAT_ID` to the admin's numeric Telegram chat ID. The admin must first open the bot and send `/start` so Telegram permits the bot to message them. Users can choose Admin Support or ask for a human. The admin replies:
`/reply USER_CHAT_ID message text`

For a production-ready admin workflow, add a ticket database, privacy notice, role checks, and persistent storage.

## Important limitations
- Render Free services may spin down and are not suitable for guaranteed 24/7 support.
- The included starter does not persist conversations or registrations. Render's local filesystem may be ephemeral. Add a persistent database before relying on it for student records.
- OpenAI API usage is billed separately from ChatGPT subscriptions.
- Never commit `.env`, bot tokens, or API keys to GitHub. Use Render Environment settings.
- Test with a private account before sharing the bot publicly.

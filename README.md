# Fahad Discord Bot

A Discord bot built with discord.py

## Setup

### 1. Create a Discord Application
- Go to [Discord Developer Portal](https://discord.com/developers/applications)
- Click "New Application"
- Give it a name (e.g., "Fahad Bot")
- Go to "Bot" → "Add Bot"
- Copy the token (this is your `DISCORD_TOKEN`)

### 2. Set Permissions
- In Developer Portal, go to "OAuth2" → "URL Generator"
- Select scopes: `bot`
- Select permissions:
  - Read Messages/View Channels
  - Send Messages
  - Read Message History
- Copy the generated URL and open it to invite the bot to your server

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment
- Copy `.env.example` to `.env`
- Add your bot token to `.env`:
```
DISCORD_TOKEN=your_actual_token_here
```

### 5. Run the Bot
```bash
python bot.py
```

## Commands
- `!hello` - Say hello
- `!ping` - Check bot latency

## Hosting Options
- **Local**: Run on your machine (must keep it running)
- **Cloud**: Deploy to Heroku, Railway, Replit, or DigitalOcean

## Resources
- [discord.py Documentation](https://discordpy.readthedocs.io/)
- [Discord Developer Portal](https://discord.com/developers/)
- [Discord.py Tutorial](https://github.com/Rapptz/discord.py)

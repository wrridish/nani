# Discord Invite Tracking Bot

## Overview

This is a Discord bot built with Python and discord.py that provides comprehensive invite tracking, giveaway management, staff administration, and server management tools for Discord servers. The bot focuses on tracking member invitations, managing server giveaways, and providing administrative utilities to help Discord server owners manage their communities effectively.

## User Preferences

Preferred communication style: Simple, everyday language.

## Recent Changes (August 16, 2025)

**Complete UI Format Restoration**: 
- Fixed `/invites` command color to red (matching user screenshots)
- Updated `/leaderboard` to use user mentions (pings) instead of display names
- Fixed `/claimcheck` to use user mention instead of display name
- Restored `/promote` and `/demote` exact formatting with user photos and staff timestamps
- Added `/testwelcome` command for testing welcome message system

**Giveaway System Enhancements**: 
- Fixed giveaway end results to match exact user screenshot format
- Added winner ping message before embed (separate message)
- Removed all DM functionality as specifically requested by user
- Added ticket channel reference in results
- Updated result embed to red color matching user requirements
- Results now show "Congratulations!" format with proper structure

**Command Format Corrections**:
- All invite tracking commands now use exact original formatting
- Staff promotion/demotion logs show user photo (right) + staff info (bottom)
- Welcome system fully functional with invite attribution and fake account detection
- Leaderboard pings users to match original bot behavior

## System Architecture

### Backend Architecture
- **Language**: Python 3.x with discord.py framework
- **Architecture Pattern**: Event-driven bot with modular command structure using Discord slash commands
- **Bot Framework**: Discord.py with full intents for comprehensive server monitoring and member tracking
- **Database Layer**: Custom SQLite wrapper class with threading locks for concurrent access safety
- **Deployment**: Flask-based keep-alive server designed for hosting on platforms like Replit

### Core Design Decisions

**Event-Driven Invite Tracking**: The bot implements sophisticated invite tracking by maintaining invite caches and comparing Discord invite statistics before and after member joins. This approach handles invite attribution by detecting changes in invite usage counts across the server.

**Threaded Database Access**: The Database class uses threading locks to ensure data consistency when multiple operations access SQLite concurrently. This prevents race conditions during high-activity periods when multiple users join simultaneously.

**Configuration-Driven UI**: Colors, emojis, and message templates are centralized in configuration dictionaries (COLORS and EMOJIS), allowing easy theming and consistent visual presentation across all bot interactions.

**Slash Command Interface**: The bot prioritizes Discord's modern slash command system as the primary user interface, providing organized command categories for different functionality areas.

### Database Schema
- **user_invites**: Composite primary key (user_id, guild_id) tracking invite metrics including total invites, left invites, fake invites, bonus invites, and claimed invites
- **invite_codes**: Primary key (code, guild_id) storing invite metadata including inviter information, usage counts, and creation timestamps
- **invite_relationships**: Auto-incrementing primary key tracking the relationship between inviters and invited users with join timestamps
- **giveaways**: Auto-incrementing primary key managing giveaway lifecycle, participant data, and winner selection processes

### Command Categories
**Invite Management**: Tracking and managing server invites with commands for viewing stats, leaderboards, and manual adjustments
**Staff Tools**: Administrative commands for role management and staff logging configuration
**Giveaway System**: Complete giveaway management including creation, listing, ending, and winner selection
**Server Administration**: Channel configuration and moderation logging setup

### Background Processing
The bot implements Discord.py's task system for automated operations like giveaway monitoring and invite cache maintenance, ensuring consistent background processing without blocking user interactions.

## External Dependencies

### Core Dependencies
- **discord.py**: Primary Discord API wrapper for bot functionality and event handling
- **Flask**: Lightweight web framework for keep-alive server functionality on hosting platforms
- **SQLite3**: Built-in Python database engine for persistent data storage

### Environment Configuration
- **DISCORD_TOKEN**: Required environment variable for Discord bot authentication
- **Replit Hosting**: Architecture designed for cloud hosting with keep-alive server to prevent sleeping

### Discord API Integration
- **Full Intents**: Bot requires privileged intents for member tracking and invite monitoring
- **Slash Commands**: Modern Discord command interface for user interactions
- **Event Handlers**: Comprehensive event listening for member joins, invite changes, and server activities
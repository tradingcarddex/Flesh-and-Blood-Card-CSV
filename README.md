# Flesh and Blood Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Flesh and Blood TCG set (**403 sets**, **16,646 cards**).

**Browse the full [Flesh and Blood Card Database](https://fleshandblood.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Flesh and Blood TCG set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://fleshandblood.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/Flesh-and-Blood-Card-CSV/main/2020/FAB-Welcome-to-Rathe-Unlimited-Revised.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/Flesh-and-Blood-Card-CSV/main/2020/FAB-Welcome-to-Rathe-Unlimited-Revised.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/Flesh-and-Blood-Card-CSV/main/2020/FAB-Welcome-to-Rathe-Unlimited-Revised.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/Flesh-and-Blood-Card-CSV/main/2020/FAB-Welcome-to-Rathe-Unlimited-Revised.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Flesh and Blood Card Database](https://fleshandblood.tradingcarddex.com/database) covers every Flesh and Blood TCG set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [Flesh and Blood Card Database](https://fleshandblood.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Flesh and Blood Card CSV Index

## Overview

| Group | Sets | Cards |
|---|---:|---:|
| Other | 19 | 55 |
| 2018 | 1 | 4 |
| 2019 | 9 | 683 |
| 2020 | 12 | 2,269 |
| 2021 | 29 | 2,839 |
| 2022 | 41 | 2,087 |
| 2023 | 66 | 2,072 |
| 2024 | 90 | 2,356 |
| 2025 | 69 | 2,167 |
| 2026 | 45 | 1,976 |
| 2027 | 22 | 138 |

**Total: 403 sets (16,646 cards) across 11 groups**

---

## Sets

### Other (19 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Armory - Evergreen](https://fleshandblood.tradingcarddex.com/sets/armory-evergreen-card-list) | 6 | [`Other/FAB-Armory-Evergreen.csv`](Other/FAB-Armory-Evergreen.csv) |
| [Ira Welcome Deck (2020)](https://fleshandblood.tradingcarddex.com/sets/ira-welcome-deck-2020--card-list) | 12 | [`Other/FAB-Ira-Welcome-Deck-2020.csv`](Other/FAB-Ira-Welcome-Deck-2020.csv) |
| [Judge Pack - Season 1](https://fleshandblood.tradingcarddex.com/sets/judge-pack-season-1-card-list) | 6 | [`Other/FAB-Judge-Pack-Season-1.csv`](Other/FAB-Judge-Pack-Season-1.csv) |
| [Judge Support - 2021](https://fleshandblood.tradingcarddex.com/sets/judge-support-2021-card-list) | 1 | [`Other/FAB-Judge-Support-2021.csv`](Other/FAB-Judge-Support-2021.csv) |
| [Judge Support - 2022](https://fleshandblood.tradingcarddex.com/sets/judge-support-2022-card-list) | 3 | [`Other/FAB-Judge-Support-2022.csv`](Other/FAB-Judge-Support-2022.csv) |
| [Judge Support - Premier 2022](https://fleshandblood.tradingcarddex.com/sets/judge-support-premier-2022-card-list) | 3 | [`Other/FAB-Judge-Support-Premier-2022.csv`](Other/FAB-Judge-Support-Premier-2022.csv) |
| [Judge Support - Premier 2023](https://fleshandblood.tradingcarddex.com/sets/judge-support-premier-2023-card-list) | 1 | [`Other/FAB-Judge-Support-Premier-2023.csv`](Other/FAB-Judge-Support-Premier-2023.csv) |
| [Marketing - Alpha Investments](https://fleshandblood.tradingcarddex.com/sets/marketing-alpha-investments-card-list) | 1 | [`Other/FAB-Marketing-Alpha-Investments.csv`](Other/FAB-Marketing-Alpha-Investments.csv) |
| [Marketing - Channel Fireball Marketplace](https://fleshandblood.tradingcarddex.com/sets/marketing-channel-fireball-marketplace-card-list) | 3 | [`Other/FAB-Marketing-Channel-Fireball-Marketplace.csv`](Other/FAB-Marketing-Channel-Fireball-Marketplace.csv) |
| [Marketing - James White Signing Card](https://fleshandblood.tradingcarddex.com/sets/marketing-james-white-signing-card-card-list) | 3 | [`Other/FAB-Marketing-James-White-Signing-Card.csv`](Other/FAB-Marketing-James-White-Signing-Card.csv) |
| [Marketing - Local Game Stores](https://fleshandblood.tradingcarddex.com/sets/marketing-local-game-stores-card-list) | 3 | [`Other/FAB-Marketing-Local-Game-Stores.csv`](Other/FAB-Marketing-Local-Game-Stores.csv) |
| [Marketing - Mighty Ape](https://fleshandblood.tradingcarddex.com/sets/marketing-mighty-ape-card-list) | 1 | [`Other/FAB-Marketing-Mighty-Ape.csv`](Other/FAB-Marketing-Mighty-Ape.csv) |
| [Marketing - Monarch Mentors](https://fleshandblood.tradingcarddex.com/sets/marketing-monarch-mentors-card-list) | 4 | [`Other/FAB-Marketing-Monarch-Mentors.csv`](Other/FAB-Marketing-Monarch-Mentors.csv) |
| [Marketing - Singapore 2023](https://fleshandblood.tradingcarddex.com/sets/marketing-singapore-2023-card-list) | 1 | [`Other/FAB-Marketing-Singapore-2023.csv`](Other/FAB-Marketing-Singapore-2023.csv) |
| [Marketing - Taiwan 2021](https://fleshandblood.tradingcarddex.com/sets/marketing-taiwan-2021-card-list) | 1 | [`Other/FAB-Marketing-Taiwan-2021.csv`](Other/FAB-Marketing-Taiwan-2021.csv) |
| [Marketing - Team Covenant](https://fleshandblood.tradingcarddex.com/sets/marketing-team-covenant-card-list) | 1 | [`Other/FAB-Marketing-Team-Covenant.csv`](Other/FAB-Marketing-Team-Covenant.csv) |
| [Marketing - Weta Statue](https://fleshandblood.tradingcarddex.com/sets/marketing-weta-statue-card-list) | 1 | [`Other/FAB-Marketing-Weta-Statue.csv`](Other/FAB-Marketing-Weta-Statue.csv) |
| [Organized Play Support - Tales of Aria Briar 2022](https://fleshandblood.tradingcarddex.com/sets/organized-play-support-tales-of-aria-briar-2022-card-list) | 3 | [`Other/FAB-Organized-Play-Support-Tales-of-Aria-Briar-2022.csv`](Other/FAB-Organized-Play-Support-Tales-of-Aria-Briar-2022.csv) |
| [Release Celebration](https://fleshandblood.tradingcarddex.com/sets/release-celebration-card-list) | 1 | [`Other/FAB-Release-Celebration.csv`](Other/FAB-Release-Celebration.csv) |

### 2018 (1 set)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Slingshot Underground](https://fleshandblood.tradingcarddex.com/sets/slingshot-underground-card-list) | 4 | [`2018/FAB-Slingshot-Underground.csv`](2018/FAB-Slingshot-Underground.csv) |

### 2019 (9 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Ira Welcome Deck (2018)](https://fleshandblood.tradingcarddex.com/sets/ira-welcome-deck-2018--card-list) | 12 | [`2019/FAB-Ira-Welcome-Deck-2018.csv`](2019/FAB-Ira-Welcome-Deck-2018.csv) |
| [Armory - Season 1](https://fleshandblood.tradingcarddex.com/sets/armory-season-1-card-list) | 8 | [`2019/FAB-Armory-Season-1.csv`](2019/FAB-Armory-Season-1.csv) |
| [Bravo, Showstopper - Hero Deck](https://fleshandblood.tradingcarddex.com/sets/bravo-showstopper-hero-deck-card-list) | 29 | [`2019/FAB-Bravo-Showstopper-Hero-Deck.csv`](2019/FAB-Bravo-Showstopper-Hero-Deck.csv) |
| [Dorinthea Ironsong - Hero Deck](https://fleshandblood.tradingcarddex.com/sets/dorinthea-ironsong-hero-deck-card-list) | 30 | [`2019/FAB-Dorinthea-Ironsong-Hero-Deck.csv`](2019/FAB-Dorinthea-Ironsong-Hero-Deck.csv) |
| [Katsu, the Wanderer - Hero Deck](https://fleshandblood.tradingcarddex.com/sets/katsu-the-wanderer-hero-deck-card-list) | 30 | [`2019/FAB-Katsu-the-Wanderer-Hero-Deck.csv`](2019/FAB-Katsu-the-Wanderer-Hero-Deck.csv) |
| [Premier Organized Play - Welcome to Rathe](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-welcome-to-rathe-card-list) | 14 | [`2019/FAB-Premier-Organized-Play-Welcome-to-Rathe.csv`](2019/FAB-Premier-Organized-Play-Welcome-to-Rathe.csv) |
| [Rhinar, Reckless Rampage - Hero Deck](https://fleshandblood.tradingcarddex.com/sets/rhinar-reckless-rampage-hero-deck-card-list) | 32 | [`2019/FAB-Rhinar-Reckless-Rampage-Hero-Deck.csv`](2019/FAB-Rhinar-Reckless-Rampage-Hero-Deck.csv) |
| [Welcome to Rathe](https://fleshandblood.tradingcarddex.com/sets/welcome-to-rathe-card-list) | 513 | [`2019/FAB-Welcome-to-Rathe.csv`](2019/FAB-Welcome-to-Rathe.csv) |
| [Organized Play Support - Limited Calling 2019](https://fleshandblood.tradingcarddex.com/sets/organized-play-support-limited-calling-2019-card-list) | 15 | [`2019/FAB-Organized-Play-Support-Limited-Calling-2019.csv`](2019/FAB-Organized-Play-Support-Limited-Calling-2019.csv) |

### 2020 (12 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Armory - Season 2](https://fleshandblood.tradingcarddex.com/sets/armory-season-2-card-list) | 8 | [`2020/FAB-Armory-Season-2.csv`](2020/FAB-Armory-Season-2.csv) |
| [Pre-release - Arcane Rising](https://fleshandblood.tradingcarddex.com/sets/pre-release-arcane-rising-card-list) | 4 | [`2020/FAB-Pre-release-Arcane-Rising.csv`](2020/FAB-Pre-release-Arcane-Rising.csv) |
| [Arcane Rising](https://fleshandblood.tradingcarddex.com/sets/arcane-rising-card-list) | 509 | [`2020/FAB-Arcane-Rising.csv`](2020/FAB-Arcane-Rising.csv) |
| [Buy-a-Box - Arcane Rising](https://fleshandblood.tradingcarddex.com/sets/buy-a-box-arcane-rising-card-list) | 4 | [`2020/FAB-Buy-a-Box-Arcane-Rising.csv`](2020/FAB-Buy-a-Box-Arcane-Rising.csv) |
| [Premier Organized Play - Arcane Rising](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-arcane-rising-card-list) | 9 | [`2020/FAB-Premier-Organized-Play-Arcane-Rising.csv`](2020/FAB-Premier-Organized-Play-Arcane-Rising.csv) |
| [Buy-a-Box - Crucible of War](https://fleshandblood.tradingcarddex.com/sets/buy-a-box-crucible-of-war-card-list) | 4 | [`2020/FAB-Buy-a-Box-Crucible-of-War.csv`](2020/FAB-Buy-a-Box-Crucible-of-War.csv) |
| [Crucible of War](https://fleshandblood.tradingcarddex.com/sets/crucible-of-war-card-list) | 372 | [`2020/FAB-Crucible-of-War.csv`](2020/FAB-Crucible-of-War.csv) |
| [Welcome Event - Europe and Canada](https://fleshandblood.tradingcarddex.com/sets/welcome-event-europe-and-canada-card-list) | 1 | [`2020/FAB-Welcome-Event-Europe-and-Canada.csv`](2020/FAB-Welcome-Event-Europe-and-Canada.csv) |
| [Welcome to Rathe - Unlimited](https://fleshandblood.tradingcarddex.com/sets/welcome-to-rathe-unlimited-card-list) | 449 | [`2020/FAB-Welcome-to-Rathe-Unlimited.csv`](2020/FAB-Welcome-to-Rathe-Unlimited.csv) |
| [Welcome to Rathe - Unlimited Revised](https://fleshandblood.tradingcarddex.com/sets/welcome-to-rathe-unlimited-revised-card-list) | 443 | [`2020/FAB-Welcome-to-Rathe-Unlimited-Revised.csv`](2020/FAB-Welcome-to-Rathe-Unlimited-Revised.csv) |
| [Arcane Rising - Unlimited](https://fleshandblood.tradingcarddex.com/sets/arcane-rising-unlimited-card-list) | 436 | [`2020/FAB-Arcane-Rising-Unlimited.csv`](2020/FAB-Arcane-Rising-Unlimited.csv) |
| [Armory - Season 3](https://fleshandblood.tradingcarddex.com/sets/armory-season-3-card-list) | 30 | [`2020/FAB-Armory-Season-3.csv`](2020/FAB-Armory-Season-3.csv) |

### 2021 (29 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [National Championship - 2021](https://fleshandblood.tradingcarddex.com/sets/national-championship-2021-card-list) | 3 | [`2021/FAB-National-Championship-2021.csv`](2021/FAB-National-Championship-2021.csv) |
| [Skirmish - Season 1](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-1-card-list) | 3 | [`2021/FAB-Skirmish-Season-1.csv`](2021/FAB-Skirmish-Season-1.csv) |
| [Pre-release - Monarch](https://fleshandblood.tradingcarddex.com/sets/pre-release-monarch-card-list) | 2 | [`2021/FAB-Pre-release-Monarch.csv`](2021/FAB-Pre-release-Monarch.csv) |
| [Armory - Season 4](https://fleshandblood.tradingcarddex.com/sets/armory-season-4-card-list) | 19 | [`2021/FAB-Armory-Season-4.csv`](2021/FAB-Armory-Season-4.csv) |
| [Buy-a-Box - Monarch](https://fleshandblood.tradingcarddex.com/sets/buy-a-box-monarch-card-list) | 4 | [`2021/FAB-Buy-a-Box-Monarch.csv`](2021/FAB-Buy-a-Box-Monarch.csv) |
| [Marketing - Content Creators Monarch](https://fleshandblood.tradingcarddex.com/sets/marketing-content-creators-monarch-card-list) | 6 | [`2021/FAB-Marketing-Content-Creators-Monarch.csv`](2021/FAB-Marketing-Content-Creators-Monarch.csv) |
| [Marketing - Team Covenant Monarch](https://fleshandblood.tradingcarddex.com/sets/marketing-team-covenant-monarch-card-list) | 1 | [`2021/FAB-Marketing-Team-Covenant-Monarch.csv`](2021/FAB-Marketing-Team-Covenant-Monarch.csv) |
| [Monarch](https://fleshandblood.tradingcarddex.com/sets/monarch-card-list) | 619 | [`2021/FAB-Monarch.csv`](2021/FAB-Monarch.csv) |
| [Premier Organized Play - Monarch](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-monarch-card-list) | 4 | [`2021/FAB-Premier-Organized-Play-Monarch.csv`](2021/FAB-Premier-Organized-Play-Monarch.csv) |
| [Boltyn - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/boltyn-blitz-deck-card-list) | 30 | [`2021/FAB-Boltyn-Blitz-Deck.csv`](2021/FAB-Boltyn-Blitz-Deck.csv) |
| [Chane - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/chane-blitz-deck-card-list) | 30 | [`2021/FAB-Chane-Blitz-Deck.csv`](2021/FAB-Chane-Blitz-Deck.csv) |
| [Levia - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/levia-blitz-deck-card-list) | 29 | [`2021/FAB-Levia-Blitz-Deck.csv`](2021/FAB-Levia-Blitz-Deck.csv) |
| [Prism - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/prism-blitz-deck-card-list) | 30 | [`2021/FAB-Prism-Blitz-Deck.csv`](2021/FAB-Prism-Blitz-Deck.csv) |
| [Monarch - Unlimited](https://fleshandblood.tradingcarddex.com/sets/monarch-unlimited-card-list) | 607 | [`2021/FAB-Monarch-Unlimited.csv`](2021/FAB-Monarch-Unlimited.csv) |
| [Skirmish - Season 2](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-2-card-list) | 6 | [`2021/FAB-Skirmish-Season-2.csv`](2021/FAB-Skirmish-Season-2.csv) |
| [Crucible of War - Unlimited](https://fleshandblood.tradingcarddex.com/sets/crucible-of-war-unlimited-card-list) | 374 | [`2021/FAB-Crucible-of-War-Unlimited.csv`](2021/FAB-Crucible-of-War-Unlimited.csv) |
| [Road to Nationals - 2021](https://fleshandblood.tradingcarddex.com/sets/road-to-nationals-2021-card-list) | 7 | [`2021/FAB-Road-to-Nationals-2021.csv`](2021/FAB-Road-to-Nationals-2021.csv) |
| [Armory - Season 5](https://fleshandblood.tradingcarddex.com/sets/armory-season-5-card-list) | 15 | [`2021/FAB-Armory-Season-5.csv`](2021/FAB-Armory-Season-5.csv) |
| [Pre-release - Tales of Aria](https://fleshandblood.tradingcarddex.com/sets/pre-release-tales-of-aria-card-list) | 3 | [`2021/FAB-Pre-release-Tales-of-Aria.csv`](2021/FAB-Pre-release-Tales-of-Aria.csv) |
| [Briar - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/briar-blitz-deck-card-list) | 32 | [`2021/FAB-Briar-Blitz-Deck.csv`](2021/FAB-Briar-Blitz-Deck.csv) |
| [Lexi - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/lexi-blitz-deck-card-list) | 30 | [`2021/FAB-Lexi-Blitz-Deck.csv`](2021/FAB-Lexi-Blitz-Deck.csv) |
| [Marketing - Alpha Investments Tales of Aria](https://fleshandblood.tradingcarddex.com/sets/marketing-alpha-investments-tales-of-aria-card-list) | 2 | [`2021/FAB-Marketing-Alpha-Investments-Tales-of-Aria.csv`](2021/FAB-Marketing-Alpha-Investments-Tales-of-Aria.csv) |
| [Marketing - Team Covenant Tales of Aria](https://fleshandblood.tradingcarddex.com/sets/marketing-team-covenant-tales-of-aria-card-list) | 1 | [`2021/FAB-Marketing-Team-Covenant-Tales-of-Aria.csv`](2021/FAB-Marketing-Team-Covenant-Tales-of-Aria.csv) |
| [Oldhim - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/oldhim-blitz-deck-card-list) | 33 | [`2021/FAB-Oldhim-Blitz-Deck.csv`](2021/FAB-Oldhim-Blitz-Deck.csv) |
| [Premier Organized Play - Everfest 2021](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-everfest-2021-card-list) | 2 | [`2021/FAB-Premier-Organized-Play-Everfest-2021.csv`](2021/FAB-Premier-Organized-Play-Everfest-2021.csv) |
| [Premier Organized Play - Tales of Aria](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-tales-of-aria-card-list) | 6 | [`2021/FAB-Premier-Organized-Play-Tales-of-Aria.csv`](2021/FAB-Premier-Organized-Play-Tales-of-Aria.csv) |
| [Tales of Aria](https://fleshandblood.tradingcarddex.com/sets/tales-of-aria-card-list) | 470 | [`2021/FAB-Tales-of-Aria.csv`](2021/FAB-Tales-of-Aria.csv) |
| [Tales of Aria - Unlimited](https://fleshandblood.tradingcarddex.com/sets/tales-of-aria-unlimited-card-list) | 465 | [`2021/FAB-Tales-of-Aria-Unlimited.csv`](2021/FAB-Tales-of-Aria-Unlimited.csv) |
| [Skirmish - Season 3](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-3-card-list) | 6 | [`2021/FAB-Skirmish-Season-3.csv`](2021/FAB-Skirmish-Season-3.csv) |

### 2022 (41 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Armory - Season 6](https://fleshandblood.tradingcarddex.com/sets/armory-season-6-card-list) | 19 | [`2022/FAB-Armory-Season-6.csv`](2022/FAB-Armory-Season-6.csv) |
| [Cosplay - 2022](https://fleshandblood.tradingcarddex.com/sets/cosplay-2022-card-list) | 1 | [`2022/FAB-Cosplay-2022.csv`](2022/FAB-Cosplay-2022.csv) |
| [Prize Wall - Exclusive 2022](https://fleshandblood.tradingcarddex.com/sets/prize-wall-exclusive-2022-card-list) | 2 | [`2022/FAB-Prize-Wall-Exclusive-2022.csv`](2022/FAB-Prize-Wall-Exclusive-2022.csv) |
| [Farewell - Welcome to Rathe](https://fleshandblood.tradingcarddex.com/sets/farewell-welcome-to-rathe-card-list) | 4 | [`2022/FAB-Farewell-Welcome-to-Rathe.csv`](2022/FAB-Farewell-Welcome-to-Rathe.csv) |
| [Everfest](https://fleshandblood.tradingcarddex.com/sets/everfest-card-list) | 410 | [`2022/FAB-Everfest.csv`](2022/FAB-Everfest.csv) |
| [Marketing - Alpha Investments Everfest](https://fleshandblood.tradingcarddex.com/sets/marketing-alpha-investments-everfest-card-list) | 3 | [`2022/FAB-Marketing-Alpha-Investments-Everfest.csv`](2022/FAB-Marketing-Alpha-Investments-Everfest.csv) |
| [Marketing - Team Covenant Everfest](https://fleshandblood.tradingcarddex.com/sets/marketing-team-covenant-everfest-card-list) | 1 | [`2022/FAB-Marketing-Team-Covenant-Everfest.csv`](2022/FAB-Marketing-Team-Covenant-Everfest.csv) |
| [Premier Organized Play - Everfest 2022](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-everfest-2022-card-list) | 2 | [`2022/FAB-Premier-Organized-Play-Everfest-2022.csv`](2022/FAB-Premier-Organized-Play-Everfest-2022.csv) |
| [Prize Wall - Everfest](https://fleshandblood.tradingcarddex.com/sets/prize-wall-everfest-card-list) | 2 | [`2022/FAB-Prize-Wall-Everfest.csv`](2022/FAB-Prize-Wall-Everfest.csv) |
| [Organized Play Support - Artists 2022](https://fleshandblood.tradingcarddex.com/sets/organized-play-support-artists-2022-card-list) | 1 | [`2022/FAB-Organized-Play-Support-Artists-2022.csv`](2022/FAB-Organized-Play-Support-Artists-2022.csv) |
| [ProQuest - Season 1 and 2](https://fleshandblood.tradingcarddex.com/sets/proquest-season-1-and-2-card-list) | 16 | [`2022/FAB-ProQuest-Season-1-and-2.csv`](2022/FAB-ProQuest-Season-1-and-2.csv) |
| [Calling - Indianapolis 2022](https://fleshandblood.tradingcarddex.com/sets/calling-indianapolis-2022-card-list) | 1 | [`2022/FAB-Calling-Indianapolis-2022.csv`](2022/FAB-Calling-Indianapolis-2022.csv) |
| [Skirmish - Season 4](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-4-card-list) | 1 | [`2022/FAB-Skirmish-Season-4.csv`](2022/FAB-Skirmish-Season-4.csv) |
| [History Pack 1](https://fleshandblood.tradingcarddex.com/sets/history-pack-1-card-list) | 427 | [`2022/FAB-History-Pack-1.csv`](2022/FAB-History-Pack-1.csv) |
| [Pro Tour - New Jersey 2022](https://fleshandblood.tradingcarddex.com/sets/pro-tour-new-jersey-2022-card-list) | 1 | [`2022/FAB-Pro-Tour-New-Jersey-2022.csv`](2022/FAB-Pro-Tour-New-Jersey-2022.csv) |
| [Pro Tour Champion Cards](https://fleshandblood.tradingcarddex.com/sets/pro-tour-champion-cards-card-list) | 19 | [`2022/FAB-Pro-Tour-Champion-Cards.csv`](2022/FAB-Pro-Tour-Champion-Cards.csv) |
| [Classic Battles: Rhinar vs Dorinthea](https://fleshandblood.tradingcarddex.com/sets/classic-battles-rhinar-vs-dorinthea-card-list) | 55 | [`2022/FAB-Classic-Battles-Rhinar-vs-Dorinthea.csv`](2022/FAB-Classic-Battles-Rhinar-vs-Dorinthea.csv) |
| [Armory - Season 7](https://fleshandblood.tradingcarddex.com/sets/armory-season-7-card-list) | 9 | [`2022/FAB-Armory-Season-7.csv`](2022/FAB-Armory-Season-7.csv) |
| [World Premiere - Uprising](https://fleshandblood.tradingcarddex.com/sets/world-premiere-uprising-card-list) | 3 | [`2022/FAB-World-Premiere-Uprising.csv`](2022/FAB-World-Premiere-Uprising.csv) |
| [Pre-release - Uprising](https://fleshandblood.tradingcarddex.com/sets/pre-release-uprising-card-list) | 2 | [`2022/FAB-Pre-release-Uprising.csv`](2022/FAB-Pre-release-Uprising.csv) |
| [Dromai - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/dromai-blitz-deck-card-list) | 29 | [`2022/FAB-Dromai-Blitz-Deck.csv`](2022/FAB-Dromai-Blitz-Deck.csv) |
| [Fai - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/fai-blitz-deck-card-list) | 27 | [`2022/FAB-Fai-Blitz-Deck.csv`](2022/FAB-Fai-Blitz-Deck.csv) |
| [Marketing - Alpha Investments Uprising](https://fleshandblood.tradingcarddex.com/sets/marketing-alpha-investments-uprising-card-list) | 1 | [`2022/FAB-Marketing-Alpha-Investments-Uprising.csv`](2022/FAB-Marketing-Alpha-Investments-Uprising.csv) |
| [Marketing - Breaking Point Uprising](https://fleshandblood.tradingcarddex.com/sets/marketing-breaking-point-uprising-card-list) | 1 | [`2022/FAB-Marketing-Breaking-Point-Uprising.csv`](2022/FAB-Marketing-Breaking-Point-Uprising.csv) |
| [Marketing - Content Creators Uprising](https://fleshandblood.tradingcarddex.com/sets/marketing-content-creators-uprising-card-list) | 1 | [`2022/FAB-Marketing-Content-Creators-Uprising.csv`](2022/FAB-Marketing-Content-Creators-Uprising.csv) |
| [Marketing - Team Covenant Uprising](https://fleshandblood.tradingcarddex.com/sets/marketing-team-covenant-uprising-card-list) | 1 | [`2022/FAB-Marketing-Team-Covenant-Uprising.csv`](2022/FAB-Marketing-Team-Covenant-Uprising.csv) |
| [Premier Organized Play - Uprising](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-uprising-card-list) | 6 | [`2022/FAB-Premier-Organized-Play-Uprising.csv`](2022/FAB-Premier-Organized-Play-Uprising.csv) |
| [Uprising](https://fleshandblood.tradingcarddex.com/sets/uprising-card-list) | 470 | [`2022/FAB-Uprising.csv`](2022/FAB-Uprising.csv) |
| [Road to Nationals - 2022](https://fleshandblood.tradingcarddex.com/sets/road-to-nationals-2022-card-list) | 5 | [`2022/FAB-Road-to-Nationals-2022.csv`](2022/FAB-Road-to-Nationals-2022.csv) |
| [Skirmish - Season 5](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-5-card-list) | 3 | [`2022/FAB-Skirmish-Season-5.csv`](2022/FAB-Skirmish-Season-5.csv) |
| [Calling - Baltimore 2022](https://fleshandblood.tradingcarddex.com/sets/calling-baltimore-2022-card-list) | 1 | [`2022/FAB-Calling-Baltimore-2022.csv`](2022/FAB-Calling-Baltimore-2022.csv) |
| [Pro Tour - Lille 2022](https://fleshandblood.tradingcarddex.com/sets/pro-tour-lille-2022-card-list) | 1 | [`2022/FAB-Pro-Tour-Lille-2022.csv`](2022/FAB-Pro-Tour-Lille-2022.csv) |
| [Calling - Charlotte 2022](https://fleshandblood.tradingcarddex.com/sets/calling-charlotte-2022-card-list) | 1 | [`2022/FAB-Calling-Charlotte-2022.csv`](2022/FAB-Calling-Charlotte-2022.csv) |
| [Armory - Season 8](https://fleshandblood.tradingcarddex.com/sets/armory-season-8-card-list) | 17 | [`2022/FAB-Armory-Season-8.csv`](2022/FAB-Armory-Season-8.csv) |
| [Pre-release - Dynasty](https://fleshandblood.tradingcarddex.com/sets/pre-release-dynasty-card-list) | 1 | [`2022/FAB-Pre-release-Dynasty.csv`](2022/FAB-Pre-release-Dynasty.csv) |
| [World Championship - 2022](https://fleshandblood.tradingcarddex.com/sets/world-championship-2022-card-list) | 2 | [`2022/FAB-World-Championship-2022.csv`](2022/FAB-World-Championship-2022.csv) |
| [Dynasty](https://fleshandblood.tradingcarddex.com/sets/dynasty-card-list) | 529 | [`2022/FAB-Dynasty.csv`](2022/FAB-Dynasty.csv) |
| [Marketing - Alpha Investments Dynasty](https://fleshandblood.tradingcarddex.com/sets/marketing-alpha-investments-dynasty-card-list) | 3 | [`2022/FAB-Marketing-Alpha-Investments-Dynasty.csv`](2022/FAB-Marketing-Alpha-Investments-Dynasty.csv) |
| [Marketing - Team Covenant Dynasty](https://fleshandblood.tradingcarddex.com/sets/marketing-team-covenant-dynasty-card-list) | 3 | [`2022/FAB-Marketing-Team-Covenant-Dynasty.csv`](2022/FAB-Marketing-Team-Covenant-Dynasty.csv) |
| [Premier Organized Play - Dynasty](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-dynasty-card-list) | 2 | [`2022/FAB-Premier-Organized-Play-Dynasty.csv`](2022/FAB-Premier-Organized-Play-Dynasty.csv) |
| [Prize Wall - Dynasty](https://fleshandblood.tradingcarddex.com/sets/prize-wall-dynasty-card-list) | 4 | [`2022/FAB-Prize-Wall-Dynasty.csv`](2022/FAB-Prize-Wall-Dynasty.csv) |

### 2023 (66 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Cosplay - 2023](https://fleshandblood.tradingcarddex.com/sets/cosplay-2023-card-list) | 3 | [`2023/FAB-Cosplay-2023.csv`](2023/FAB-Cosplay-2023.csv) |
| [ProQuest - Season 3](https://fleshandblood.tradingcarddex.com/sets/proquest-season-3-card-list) | 14 | [`2023/FAB-ProQuest-Season-3.csv`](2023/FAB-ProQuest-Season-3.csv) |
| [Armory - Season 9](https://fleshandblood.tradingcarddex.com/sets/armory-season-9-card-list) | 12 | [`2023/FAB-Armory-Season-9.csv`](2023/FAB-Armory-Season-9.csv) |
| [Calling - APAC 2023](https://fleshandblood.tradingcarddex.com/sets/calling-apac-2023-card-list) | 1 | [`2023/FAB-Calling-APAC-2023.csv`](2023/FAB-Calling-APAC-2023.csv) |
| [Organized Play Support - Outsiders Traps](https://fleshandblood.tradingcarddex.com/sets/organized-play-support-outsiders-traps-card-list) | 3 | [`2023/FAB-Organized-Play-Support-Outsiders-Traps.csv`](2023/FAB-Organized-Play-Support-Outsiders-Traps.csv) |
| [Pre-release - Outsiders](https://fleshandblood.tradingcarddex.com/sets/pre-release-outsiders-card-list) | 7 | [`2023/FAB-Pre-release-Outsiders.csv`](2023/FAB-Pre-release-Outsiders.csv) |
| [Arakni - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/arakni-blitz-deck-card-list) | 32 | [`2023/FAB-Arakni-Blitz-Deck.csv`](2023/FAB-Arakni-Blitz-Deck.csv) |
| [Azalea - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/azalea-blitz-deck-card-list) | 33 | [`2023/FAB-Azalea-Blitz-Deck.csv`](2023/FAB-Azalea-Blitz-Deck.csv) |
| [Benji - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/benji-blitz-deck-card-list) | 26 | [`2023/FAB-Benji-Blitz-Deck.csv`](2023/FAB-Benji-Blitz-Deck.csv) |
| [Calling - Outsiders](https://fleshandblood.tradingcarddex.com/sets/calling-outsiders-card-list) | 1 | [`2023/FAB-Calling-Outsiders.csv`](2023/FAB-Calling-Outsiders.csv) |
| [Katsu - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/katsu-blitz-deck-card-list) | 26 | [`2023/FAB-Katsu-Blitz-Deck.csv`](2023/FAB-Katsu-Blitz-Deck.csv) |
| [Marketing - Alpha Investments Outsiders](https://fleshandblood.tradingcarddex.com/sets/marketing-alpha-investments-outsiders-card-list) | 1 | [`2023/FAB-Marketing-Alpha-Investments-Outsiders.csv`](2023/FAB-Marketing-Alpha-Investments-Outsiders.csv) |
| [Marketing - Team Covenant Outsiders](https://fleshandblood.tradingcarddex.com/sets/marketing-team-covenant-outsiders-card-list) | 2 | [`2023/FAB-Marketing-Team-Covenant-Outsiders.csv`](2023/FAB-Marketing-Team-Covenant-Outsiders.csv) |
| [Outsiders](https://fleshandblood.tradingcarddex.com/sets/outsiders-card-list) | 484 | [`2023/FAB-Outsiders.csv`](2023/FAB-Outsiders.csv) |
| [Premier Organized Play - Outsiders](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-outsiders-card-list) | 5 | [`2023/FAB-Premier-Organized-Play-Outsiders.csv`](2023/FAB-Premier-Organized-Play-Outsiders.csv) |
| [Pro Tour Champion Cards - Outsiders](https://fleshandblood.tradingcarddex.com/sets/pro-tour-champion-cards-outsiders-card-list) | 3 | [`2023/FAB-Pro-Tour-Champion-Cards-Outsiders.csv`](2023/FAB-Pro-Tour-Champion-Cards-Outsiders.csv) |
| [Riptide - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/riptide-blitz-deck-card-list) | 33 | [`2023/FAB-Riptide-Blitz-Deck.csv`](2023/FAB-Riptide-Blitz-Deck.csv) |
| [Uzuri - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/uzuri-blitz-deck-card-list) | 35 | [`2023/FAB-Uzuri-Blitz-Deck.csv`](2023/FAB-Uzuri-Blitz-Deck.csv) |
| [Bravo - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/bravo-blitz-deck-card-list) | 27 | [`2023/FAB-Bravo-Blitz-Deck.csv`](2023/FAB-Bravo-Blitz-Deck.csv) |
| [Dash - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/dash-blitz-deck-card-list) | 28 | [`2023/FAB-Dash-Blitz-Deck.csv`](2023/FAB-Dash-Blitz-Deck.csv) |
| [Dorinthea - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/dorinthea-blitz-deck-card-list) | 27 | [`2023/FAB-Dorinthea-Blitz-Deck.csv`](2023/FAB-Dorinthea-Blitz-Deck.csv) |
| [Kano - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/kano-blitz-deck-card-list) | 27 | [`2023/FAB-Kano-Blitz-Deck.csv`](2023/FAB-Kano-Blitz-Deck.csv) |
| [Rhinar - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/rhinar-blitz-deck-card-list) | 26 | [`2023/FAB-Rhinar-Blitz-Deck.csv`](2023/FAB-Rhinar-Blitz-Deck.csv) |
| [Viserai - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/viserai-blitz-deck-card-list) | 27 | [`2023/FAB-Viserai-Blitz-Deck.csv`](2023/FAB-Viserai-Blitz-Deck.csv) |
| [Skirmish - Season 6](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-6-card-list) | 4 | [`2023/FAB-Skirmish-Season-6.csv`](2023/FAB-Skirmish-Season-6.csv) |
| [Pro Tour - Baltimore 2023](https://fleshandblood.tradingcarddex.com/sets/pro-tour-baltimore-2023-card-list) | 4 | [`2023/FAB-Pro-Tour-Baltimore-2023.csv`](2023/FAB-Pro-Tour-Baltimore-2023.csv) |
| [Road to Nationals - 2023](https://fleshandblood.tradingcarddex.com/sets/road-to-nationals-2023-card-list) | 7 | [`2023/FAB-Road-to-Nationals-2023.csv`](2023/FAB-Road-to-Nationals-2023.csv) |
| [Armory - Season 10](https://fleshandblood.tradingcarddex.com/sets/armory-season-10-card-list) | 16 | [`2023/FAB-Armory-Season-10.csv`](2023/FAB-Armory-Season-10.csv) |
| [Marketing - Convention Promo 2024](https://fleshandblood.tradingcarddex.com/sets/marketing-convention-promo-2024-card-list) | 2 | [`2023/FAB-Marketing-Convention-Promo-2024.csv`](2023/FAB-Marketing-Convention-Promo-2024.csv) |
| [Battle Hardened - Baltimore 2023](https://fleshandblood.tradingcarddex.com/sets/battle-hardened-baltimore-2023-card-list) | 3 | [`2023/FAB-Battle-Hardened-Baltimore-2023.csv`](2023/FAB-Battle-Hardened-Baltimore-2023.csv) |
| [Pre-release - Dusk till Dawn](https://fleshandblood.tradingcarddex.com/sets/pre-release-dusk-till-dawn-card-list) | 5 | [`2023/FAB-Pre-release-Dusk-till-Dawn.csv`](2023/FAB-Pre-release-Dusk-till-Dawn.csv) |
| [Battle Hardened - Dusk till Dawn](https://fleshandblood.tradingcarddex.com/sets/battle-hardened-dusk-till-dawn-card-list) | 3 | [`2023/FAB-Battle-Hardened-Dusk-till-Dawn.csv`](2023/FAB-Battle-Hardened-Dusk-till-Dawn.csv) |
| [Buy-a-Box - Dusk till Dawn](https://fleshandblood.tradingcarddex.com/sets/buy-a-box-dusk-till-dawn-card-list) | 3 | [`2023/FAB-Buy-a-Box-Dusk-till-Dawn.csv`](2023/FAB-Buy-a-Box-Dusk-till-Dawn.csv) |
| [Calling - Dusk till Dawn](https://fleshandblood.tradingcarddex.com/sets/calling-dusk-till-dawn-card-list) | 3 | [`2023/FAB-Calling-Dusk-till-Dawn.csv`](2023/FAB-Calling-Dusk-till-Dawn.csv) |
| [Dusk till Dawn](https://fleshandblood.tradingcarddex.com/sets/dusk-till-dawn-card-list) | 436 | [`2023/FAB-Dusk-till-Dawn.csv`](2023/FAB-Dusk-till-Dawn.csv) |
| [Marketing - Alpha Investments Dusk till Dawn](https://fleshandblood.tradingcarddex.com/sets/marketing-alpha-investments-dusk-till-dawn-card-list) | 1 | [`2023/FAB-Marketing-Alpha-Investments-Dusk-till-Dawn.csv`](2023/FAB-Marketing-Alpha-Investments-Dusk-till-Dawn.csv) |
| [Marketing - Content Creators Dusk till Dawn](https://fleshandblood.tradingcarddex.com/sets/marketing-content-creators-dusk-till-dawn-card-list) | 1 | [`2023/FAB-Marketing-Content-Creators-Dusk-till-Dawn.csv`](2023/FAB-Marketing-Content-Creators-Dusk-till-Dawn.csv) |
| [Marketing - Dragon Shield Dusk till Dawn](https://fleshandblood.tradingcarddex.com/sets/marketing-dragon-shield-dusk-till-dawn-card-list) | 2 | [`2023/FAB-Marketing-Dragon-Shield-Dusk-till-Dawn.csv`](2023/FAB-Marketing-Dragon-Shield-Dusk-till-Dawn.csv) |
| [Marketing - Team Covenant Dusk till Dawn](https://fleshandblood.tradingcarddex.com/sets/marketing-team-covenant-dusk-till-dawn-card-list) | 1 | [`2023/FAB-Marketing-Team-Covenant-Dusk-till-Dawn.csv`](2023/FAB-Marketing-Team-Covenant-Dusk-till-Dawn.csv) |
| [Premier Organized Play - Dusk till Dawn](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-dusk-till-dawn-card-list) | 6 | [`2023/FAB-Premier-Organized-Play-Dusk-till-Dawn.csv`](2023/FAB-Premier-Organized-Play-Dusk-till-Dawn.csv) |
| [Prize Wall - Dusk till Dawn](https://fleshandblood.tradingcarddex.com/sets/prize-wall-dusk-till-dawn-card-list) | 3 | [`2023/FAB-Prize-Wall-Dusk-till-Dawn.csv`](2023/FAB-Prize-Wall-Dusk-till-Dawn.csv) |
| [Pro Tour Champion Cards - Dusk Till Dawn](https://fleshandblood.tradingcarddex.com/sets/pro-tour-champion-cards-dusk-till-dawn-card-list) | 2 | [`2023/FAB-Pro-Tour-Champion-Cards-Dusk-Till-Dawn.csv`](2023/FAB-Pro-Tour-Champion-Cards-Dusk-Till-Dawn.csv) |
| [Skirmish - Season 7](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-7-card-list) | 4 | [`2023/FAB-Skirmish-Season-7.csv`](2023/FAB-Skirmish-Season-7.csv) |
| [National Championship - 2023](https://fleshandblood.tradingcarddex.com/sets/national-championship-2023-card-list) | 1 | [`2023/FAB-National-Championship-2023.csv`](2023/FAB-National-Championship-2023.csv) |
| [Organized Play Support - Monarch Limited 2023](https://fleshandblood.tradingcarddex.com/sets/organized-play-support-monarch-limited-2023-card-list) | 11 | [`2023/FAB-Organized-Play-Support-Monarch-Limited-2023.csv`](2023/FAB-Organized-Play-Support-Monarch-Limited-2023.csv) |
| [Pre-release - Bright Lights](https://fleshandblood.tradingcarddex.com/sets/pre-release-bright-lights-card-list) | 7 | [`2023/FAB-Pre-release-Bright-Lights.csv`](2023/FAB-Pre-release-Bright-Lights.csv) |
| [Round the Table: TCC x LSS](https://fleshandblood.tradingcarddex.com/sets/round-the-table-tcc-x-lss-card-list) | 110 | [`2023/FAB-Round-the-Table-TCC-x-LSS.csv`](2023/FAB-Round-the-Table-TCC-x-LSS.csv) |
| [Social Play Kit - Melody](https://fleshandblood.tradingcarddex.com/sets/social-play-kit-melody-card-list) | 12 | [`2023/FAB-Social-Play-Kit-Melody.csv`](2023/FAB-Social-Play-Kit-Melody.csv) |
| [Armory - Season 11](https://fleshandblood.tradingcarddex.com/sets/armory-season-11-card-list) | 17 | [`2023/FAB-Armory-Season-11.csv`](2023/FAB-Armory-Season-11.csv) |
| [Battle Hardened - Bright Lights](https://fleshandblood.tradingcarddex.com/sets/battle-hardened-bright-lights-card-list) | 3 | [`2023/FAB-Battle-Hardened-Bright-Lights.csv`](2023/FAB-Battle-Hardened-Bright-Lights.csv) |
| [Bright Lights](https://fleshandblood.tradingcarddex.com/sets/bright-lights-card-list) | 475 | [`2023/FAB-Bright-Lights.csv`](2023/FAB-Bright-Lights.csv) |
| [Buy-a-Box - Bright Lights](https://fleshandblood.tradingcarddex.com/sets/buy-a-box-bright-lights-card-list) | 4 | [`2023/FAB-Buy-a-Box-Bright-Lights.csv`](2023/FAB-Buy-a-Box-Bright-Lights.csv) |
| [Calling - Bright Lights](https://fleshandblood.tradingcarddex.com/sets/calling-bright-lights-card-list) | 6 | [`2023/FAB-Calling-Bright-Lights.csv`](2023/FAB-Calling-Bright-Lights.csv) |
| [Marketing - Alpha Investments Bright Lights](https://fleshandblood.tradingcarddex.com/sets/marketing-alpha-investments-bright-lights-card-list) | 1 | [`2023/FAB-Marketing-Alpha-Investments-Bright-Lights.csv`](2023/FAB-Marketing-Alpha-Investments-Bright-Lights.csv) |
| [Marketing - Content Creators Bright Lights](https://fleshandblood.tradingcarddex.com/sets/marketing-content-creators-bright-lights-card-list) | 1 | [`2023/FAB-Marketing-Content-Creators-Bright-Lights.csv`](2023/FAB-Marketing-Content-Creators-Bright-Lights.csv) |
| [Marketing - Starcity Games Bright Lights](https://fleshandblood.tradingcarddex.com/sets/marketing-starcity-games-bright-lights-card-list) | 1 | [`2023/FAB-Marketing-Starcity-Games-Bright-Lights.csv`](2023/FAB-Marketing-Starcity-Games-Bright-Lights.csv) |
| [Marketing - Team Covenant Bright Lights](https://fleshandblood.tradingcarddex.com/sets/marketing-team-covenant-bright-lights-card-list) | 1 | [`2023/FAB-Marketing-Team-Covenant-Bright-Lights.csv`](2023/FAB-Marketing-Team-Covenant-Bright-Lights.csv) |
| [Premier Organized Play - Bright Lights](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-bright-lights-card-list) | 4 | [`2023/FAB-Premier-Organized-Play-Bright-Lights.csv`](2023/FAB-Premier-Organized-Play-Bright-Lights.csv) |
| [Prize Wall - Bright Lights](https://fleshandblood.tradingcarddex.com/sets/prize-wall-bright-lights-card-list) | 1 | [`2023/FAB-Prize-Wall-Bright-Lights.csv`](2023/FAB-Prize-Wall-Bright-Lights.csv) |
| [Pro Tour Champion Cards - Bright Lights](https://fleshandblood.tradingcarddex.com/sets/pro-tour-champion-cards-bright-lights-card-list) | 3 | [`2023/FAB-Pro-Tour-Champion-Cards-Bright-Lights.csv`](2023/FAB-Pro-Tour-Champion-Cards-Bright-Lights.csv) |
| [Judge Pack - Season 2](https://fleshandblood.tradingcarddex.com/sets/judge-pack-season-2-card-list) | 6 | [`2023/FAB-Judge-Pack-Season-2.csv`](2023/FAB-Judge-Pack-Season-2.csv) |
| [ProQuest - Season 4](https://fleshandblood.tradingcarddex.com/sets/proquest-season-4-card-list) | 10 | [`2023/FAB-ProQuest-Season-4.csv`](2023/FAB-ProQuest-Season-4.csv) |
| [Buy-a-Box - Halloween 2023](https://fleshandblood.tradingcarddex.com/sets/buy-a-box-halloween-2023-card-list) | 3 | [`2023/FAB-Buy-a-Box-Halloween-2023.csv`](2023/FAB-Buy-a-Box-Halloween-2023.csv) |
| [Marketing - Tolarian Community College Signing Card](https://fleshandblood.tradingcarddex.com/sets/marketing-tolarian-community-college-signing-card-card-list) | 1 | [`2023/FAB-Marketing-Tolarian-Community-College-Signing-Card.csv`](2023/FAB-Marketing-Tolarian-Community-College-Signing-Card.csv) |
| [World Championship - 2023](https://fleshandblood.tradingcarddex.com/sets/world-championship-2023-card-list) | 1 | [`2023/FAB-World-Championship-2023.csv`](2023/FAB-World-Championship-2023.csv) |
| [Skirmish - Season 8](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-8-card-list) | 4 | [`2023/FAB-Skirmish-Season-8.csv`](2023/FAB-Skirmish-Season-8.csv) |

### 2024 (90 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Pre-release - Heavy Hitters](https://fleshandblood.tradingcarddex.com/sets/pre-release-heavy-hitters-card-list) | 11 | [`2024/FAB-Pre-release-Heavy-Hitters.csv`](2024/FAB-Pre-release-Heavy-Hitters.csv) |
| [Armory - Season 12](https://fleshandblood.tradingcarddex.com/sets/armory-season-12-card-list) | 20 | [`2024/FAB-Armory-Season-12.csv`](2024/FAB-Armory-Season-12.csv) |
| [Battle Hardened - Heavy Hitters](https://fleshandblood.tradingcarddex.com/sets/battle-hardened-heavy-hitters-card-list) | 3 | [`2024/FAB-Battle-Hardened-Heavy-Hitters.csv`](2024/FAB-Battle-Hardened-Heavy-Hitters.csv) |
| [Betsy - Heavy Hitters Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/betsy-heavy-hitters-blitz-deck-card-list) | 32 | [`2024/FAB-Betsy-Heavy-Hitters-Blitz-Deck.csv`](2024/FAB-Betsy-Heavy-Hitters-Blitz-Deck.csv) |
| [Buy-a-Box - Heavy Hitters](https://fleshandblood.tradingcarddex.com/sets/buy-a-box-heavy-hitters-card-list) | 6 | [`2024/FAB-Buy-a-Box-Heavy-Hitters.csv`](2024/FAB-Buy-a-Box-Heavy-Hitters.csv) |
| [Calling - Heavy Hitters](https://fleshandblood.tradingcarddex.com/sets/calling-heavy-hitters-card-list) | 6 | [`2024/FAB-Calling-Heavy-Hitters.csv`](2024/FAB-Calling-Heavy-Hitters.csv) |
| [Heavy Hitters](https://fleshandblood.tradingcarddex.com/sets/heavy-hitters-card-list) | 480 | [`2024/FAB-Heavy-Hitters.csv`](2024/FAB-Heavy-Hitters.csv) |
| [Judge Pack - Season 3](https://fleshandblood.tradingcarddex.com/sets/judge-pack-season-3-card-list) | 6 | [`2024/FAB-Judge-Pack-Season-3.csv`](2024/FAB-Judge-Pack-Season-3.csv) |
| [Judge Pack - Season 4](https://fleshandblood.tradingcarddex.com/sets/judge-pack-season-4-card-list) | 6 | [`2024/FAB-Judge-Pack-Season-4.csv`](2024/FAB-Judge-Pack-Season-4.csv) |
| [Kassai - Heavy Hitters Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/kassai-heavy-hitters-blitz-deck-card-list) | 32 | [`2024/FAB-Kassai-Heavy-Hitters-Blitz-Deck.csv`](2024/FAB-Kassai-Heavy-Hitters-Blitz-Deck.csv) |
| [Kayo - Heavy Hitters Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/kayo-heavy-hitters-blitz-deck-card-list) | 32 | [`2024/FAB-Kayo-Heavy-Hitters-Blitz-Deck.csv`](2024/FAB-Kayo-Heavy-Hitters-Blitz-Deck.csv) |
| [Marketing - Alpha Investments Heavy Hitters](https://fleshandblood.tradingcarddex.com/sets/marketing-alpha-investments-heavy-hitters-card-list) | 1 | [`2024/FAB-Marketing-Alpha-Investments-Heavy-Hitters.csv`](2024/FAB-Marketing-Alpha-Investments-Heavy-Hitters.csv) |
| [Marketing - Content Creators Heavy Hitters](https://fleshandblood.tradingcarddex.com/sets/marketing-content-creators-heavy-hitters-card-list) | 1 | [`2024/FAB-Marketing-Content-Creators-Heavy-Hitters.csv`](2024/FAB-Marketing-Content-Creators-Heavy-Hitters.csv) |
| [Marketing - Starcity Games Heavy Hitters](https://fleshandblood.tradingcarddex.com/sets/marketing-starcity-games-heavy-hitters-card-list) | 1 | [`2024/FAB-Marketing-Starcity-Games-Heavy-Hitters.csv`](2024/FAB-Marketing-Starcity-Games-Heavy-Hitters.csv) |
| [Marketing - TCG Player Heavy Hitters](https://fleshandblood.tradingcarddex.com/sets/marketing-tcg-player-heavy-hitters-card-list) | 1 | [`2024/FAB-Marketing-TCG-Player-Heavy-Hitters.csv`](2024/FAB-Marketing-TCG-Player-Heavy-Hitters.csv) |
| [Marketing - Team Covenant Heavy Hitters](https://fleshandblood.tradingcarddex.com/sets/marketing-team-covenant-heavy-hitters-card-list) | 1 | [`2024/FAB-Marketing-Team-Covenant-Heavy-Hitters.csv`](2024/FAB-Marketing-Team-Covenant-Heavy-Hitters.csv) |
| [Olympia - Heavy Hitters Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/olympia-heavy-hitters-blitz-deck-card-list) | 32 | [`2024/FAB-Olympia-Heavy-Hitters-Blitz-Deck.csv`](2024/FAB-Olympia-Heavy-Hitters-Blitz-Deck.csv) |
| [Premier Organized Play - Heavy Hitters](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-heavy-hitters-card-list) | 5 | [`2024/FAB-Premier-Organized-Play-Heavy-Hitters.csv`](2024/FAB-Premier-Organized-Play-Heavy-Hitters.csv) |
| [Prize Wall - Heavy Hitters](https://fleshandblood.tradingcarddex.com/sets/prize-wall-heavy-hitters-card-list) | 4 | [`2024/FAB-Prize-Wall-Heavy-Hitters.csv`](2024/FAB-Prize-Wall-Heavy-Hitters.csv) |
| [Pro Tour Champion Cards - Heavy Hitters](https://fleshandblood.tradingcarddex.com/sets/pro-tour-champion-cards-heavy-hitters-card-list) | 5 | [`2024/FAB-Pro-Tour-Champion-Cards-Heavy-Hitters.csv`](2024/FAB-Pro-Tour-Champion-Cards-Heavy-Hitters.csv) |
| [Rhinar - Heavy Hitters Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/rhinar-heavy-hitters-blitz-deck-card-list) | 29 | [`2024/FAB-Rhinar-Heavy-Hitters-Blitz-Deck.csv`](2024/FAB-Rhinar-Heavy-Hitters-Blitz-Deck.csv) |
| [Victor - Heavy Hitters Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/victor-heavy-hitters-blitz-deck-card-list) | 32 | [`2024/FAB-Victor-Heavy-Hitters-Blitz-Deck.csv`](2024/FAB-Victor-Heavy-Hitters-Blitz-Deck.csv) |
| [Social Play Kit - Brevant](https://fleshandblood.tradingcarddex.com/sets/social-play-kit-brevant-card-list) | 8 | [`2024/FAB-Social-Play-Kit-Brevant.csv`](2024/FAB-Social-Play-Kit-Brevant.csv) |
| [Road to Nationals - 2024](https://fleshandblood.tradingcarddex.com/sets/road-to-nationals-2024-card-list) | 8 | [`2024/FAB-Road-to-Nationals-2024.csv`](2024/FAB-Road-to-Nationals-2024.csv) |
| [Pro Tour - Los Angeles 2024](https://fleshandblood.tradingcarddex.com/sets/pro-tour-los-angeles-2024-card-list) | 1 | [`2024/FAB-Pro-Tour-Los-Angeles-2024.csv`](2024/FAB-Pro-Tour-Los-Angeles-2024.csv) |
| [ProQuest - Season 5](https://fleshandblood.tradingcarddex.com/sets/proquest-season-5-card-list) | 3 | [`2024/FAB-ProQuest-Season-5.csv`](2024/FAB-ProQuest-Season-5.csv) |
| [Armory Deck - Kayo, Armed and Dangerous](https://fleshandblood.tradingcarddex.com/sets/armory-deck-kayo-armed-and-dangerous-card-list) | 30 | [`2024/FAB-Armory-Deck-Kayo-Armed-and-Dangerous.csv`](2024/FAB-Armory-Deck-Kayo-Armed-and-Dangerous.csv) |
| [Calling - Part the Mistveil](https://fleshandblood.tradingcarddex.com/sets/calling-part-the-mistveil-card-list) | 7 | [`2024/FAB-Calling-Part-the-Mistveil.csv`](2024/FAB-Calling-Part-the-Mistveil.csv) |
| [Battle Hardened - Part the Mistveil](https://fleshandblood.tradingcarddex.com/sets/battle-hardened-part-the-mistveil-card-list) | 3 | [`2024/FAB-Battle-Hardened-Part-the-Mistveil.csv`](2024/FAB-Battle-Hardened-Part-the-Mistveil.csv) |
| [Play Day - Part the Mistveil](https://fleshandblood.tradingcarddex.com/sets/play-day-part-the-mistveil-card-list) | 3 | [`2024/FAB-Play-Day-Part-the-Mistveil.csv`](2024/FAB-Play-Day-Part-the-Mistveil.csv) |
| [Pre-release - Part the Mistveil](https://fleshandblood.tradingcarddex.com/sets/pre-release-part-the-mistveil-card-list) | 27 | [`2024/FAB-Pre-release-Part-the-Mistveil.csv`](2024/FAB-Pre-release-Part-the-Mistveil.csv) |
| [Buy-a-Box - Part the Mistveil](https://fleshandblood.tradingcarddex.com/sets/buy-a-box-part-the-mistveil-card-list) | 8 | [`2024/FAB-Buy-a-Box-Part-the-Mistveil.csv`](2024/FAB-Buy-a-Box-Part-the-Mistveil.csv) |
| [Cosplay - 2024](https://fleshandblood.tradingcarddex.com/sets/cosplay-2024-card-list) | 4 | [`2024/FAB-Cosplay-2024.csv`](2024/FAB-Cosplay-2024.csv) |
| [Enigma - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/enigma-blitz-deck-card-list) | 29 | [`2024/FAB-Enigma-Blitz-Deck.csv`](2024/FAB-Enigma-Blitz-Deck.csv) |
| [Marketing - Alpha Investments Part the Mistveil](https://fleshandblood.tradingcarddex.com/sets/marketing-alpha-investments-part-the-mistveil-card-list) | 1 | [`2024/FAB-Marketing-Alpha-Investments-Part-the-Mistveil.csv`](2024/FAB-Marketing-Alpha-Investments-Part-the-Mistveil.csv) |
| [Marketing - Content Creators Part the Mistveil](https://fleshandblood.tradingcarddex.com/sets/marketing-content-creators-part-the-mistveil-card-list) | 1 | [`2024/FAB-Marketing-Content-Creators-Part-the-Mistveil.csv`](2024/FAB-Marketing-Content-Creators-Part-the-Mistveil.csv) |
| [Marketing - Dragon Shield Enigma](https://fleshandblood.tradingcarddex.com/sets/marketing-dragon-shield-enigma-card-list) | 1 | [`2024/FAB-Marketing-Dragon-Shield-Enigma.csv`](2024/FAB-Marketing-Dragon-Shield-Enigma.csv) |
| [Marketing - Dragon Shield Nuu](https://fleshandblood.tradingcarddex.com/sets/marketing-dragon-shield-nuu-card-list) | 1 | [`2024/FAB-Marketing-Dragon-Shield-Nuu.csv`](2024/FAB-Marketing-Dragon-Shield-Nuu.csv) |
| [Marketing - Starcity Games Part the Mistveil](https://fleshandblood.tradingcarddex.com/sets/marketing-starcity-games-part-the-mistveil-card-list) | 1 | [`2024/FAB-Marketing-Starcity-Games-Part-the-Mistveil.csv`](2024/FAB-Marketing-Starcity-Games-Part-the-Mistveil.csv) |
| [Marketing - Team Covenant Part the Mistveil](https://fleshandblood.tradingcarddex.com/sets/marketing-team-covenant-part-the-mistveil-card-list) | 1 | [`2024/FAB-Marketing-Team-Covenant-Part-the-Mistveil.csv`](2024/FAB-Marketing-Team-Covenant-Part-the-Mistveil.csv) |
| [Nuu - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/nuu-blitz-deck-card-list) | 29 | [`2024/FAB-Nuu-Blitz-Deck.csv`](2024/FAB-Nuu-Blitz-Deck.csv) |
| [Part the Mistveil](https://fleshandblood.tradingcarddex.com/sets/part-the-mistveil-card-list) | 458 | [`2024/FAB-Part-the-Mistveil.csv`](2024/FAB-Part-the-Mistveil.csv) |
| [Part the Mistveil - Gold Pack](https://fleshandblood.tradingcarddex.com/sets/part-the-mistveil-gold-pack-card-list) | 4 | [`2024/FAB-Part-the-Mistveil-Gold-Pack.csv`](2024/FAB-Part-the-Mistveil-Gold-Pack.csv) |
| [Premier Organized Play - Part the Mistveil](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-part-the-mistveil-card-list) | 5 | [`2024/FAB-Premier-Organized-Play-Part-the-Mistveil.csv`](2024/FAB-Premier-Organized-Play-Part-the-Mistveil.csv) |
| [Prize Wall - Part the Mistveil](https://fleshandblood.tradingcarddex.com/sets/prize-wall-part-the-mistveil-card-list) | 2 | [`2024/FAB-Prize-Wall-Part-the-Mistveil.csv`](2024/FAB-Prize-Wall-Part-the-Mistveil.csv) |
| [Zen - Blitz Deck](https://fleshandblood.tradingcarddex.com/sets/zen-blitz-deck-card-list) | 29 | [`2024/FAB-Zen-Blitz-Deck.csv`](2024/FAB-Zen-Blitz-Deck.csv) |
| [Armory - Season 13 Nuu](https://fleshandblood.tradingcarddex.com/sets/armory-season-13-nuu-card-list) | 5 | [`2024/FAB-Armory-Season-13-Nuu.csv`](2024/FAB-Armory-Season-13-Nuu.csv) |
| [Marketing - Convention Promo Part the Mistveil](https://fleshandblood.tradingcarddex.com/sets/marketing-convention-promo-part-the-mistveil-card-list) | 1 | [`2024/FAB-Marketing-Convention-Promo-Part-the-Mistveil.csv`](2024/FAB-Marketing-Convention-Promo-Part-the-Mistveil.csv) |
| [National Championship - 2024](https://fleshandblood.tradingcarddex.com/sets/national-championship-2024-card-list) | 2 | [`2024/FAB-National-Championship-2024.csv`](2024/FAB-National-Championship-2024.csv) |
| [Armory - Season 13 Enigma](https://fleshandblood.tradingcarddex.com/sets/armory-season-13-enigma-card-list) | 4 | [`2024/FAB-Armory-Season-13-Enigma.csv`](2024/FAB-Armory-Season-13-Enigma.csv) |
| [Armory Deck - Ser Boltyn, Breaker of Dawn](https://fleshandblood.tradingcarddex.com/sets/armory-deck-ser-boltyn-breaker-of-dawn-card-list) | 29 | [`2024/FAB-Armory-Deck-Ser-Boltyn-Breaker-of-Dawn.csv`](2024/FAB-Armory-Deck-Ser-Boltyn-Breaker-of-Dawn.csv) |
| [Pro Tour - Amsterdam 2024](https://fleshandblood.tradingcarddex.com/sets/pro-tour-amsterdam-2024-card-list) | 4 | [`2024/FAB-Pro-Tour-Amsterdam-2024.csv`](2024/FAB-Pro-Tour-Amsterdam-2024.csv) |
| [Pro Tour Champion Cards - Part the Mistveil](https://fleshandblood.tradingcarddex.com/sets/pro-tour-champion-cards-part-the-mistveil-card-list) | 3 | [`2024/FAB-Pro-Tour-Champion-Cards-Part-the-Mistveil.csv`](2024/FAB-Pro-Tour-Champion-Cards-Part-the-Mistveil.csv) |
| [1st Strike - Aurora](https://fleshandblood.tradingcarddex.com/sets/1st-strike-aurora-card-list) | 29 | [`2024/FAB-1st-Strike-Aurora.csv`](2024/FAB-1st-Strike-Aurora.csv) |
| [1st Strike - Terra](https://fleshandblood.tradingcarddex.com/sets/1st-strike-terra-card-list) | 30 | [`2024/FAB-1st-Strike-Terra.csv`](2024/FAB-1st-Strike-Terra.csv) |
| [Armory - Season 13 Zen](https://fleshandblood.tradingcarddex.com/sets/armory-season-13-zen-card-list) | 4 | [`2024/FAB-Armory-Season-13-Zen.csv`](2024/FAB-Armory-Season-13-Zen.csv) |
| [Armory Deck - Azalea, Ace in the Hole](https://fleshandblood.tradingcarddex.com/sets/armory-deck-azalea-ace-in-the-hole-card-list) | 37 | [`2024/FAB-Armory-Deck-Azalea-Ace-in-the-Hole.csv`](2024/FAB-Armory-Deck-Azalea-Ace-in-the-Hole.csv) |
| [Deathmatch Arena Champion Prize Card](https://fleshandblood.tradingcarddex.com/sets/deathmatch-arena-champion-prize-card-card-list) | 1 | [`2024/FAB-Deathmatch-Arena-Champion-Prize-Card.csv`](2024/FAB-Deathmatch-Arena-Champion-Prize-Card.csv) |
| [Conventions - 1st Strike](https://fleshandblood.tradingcarddex.com/sets/conventions-1st-strike-card-list) | 2 | [`2024/FAB-Conventions-1st-Strike.csv`](2024/FAB-Conventions-1st-Strike.csv) |
| [Skirmish - Season 9](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-9-card-list) | 4 | [`2024/FAB-Skirmish-Season-9.csv`](2024/FAB-Skirmish-Season-9.csv) |
| [Armory - Season 14 Florian](https://fleshandblood.tradingcarddex.com/sets/armory-season-14-florian-card-list) | 5 | [`2024/FAB-Armory-Season-14-Florian.csv`](2024/FAB-Armory-Season-14-Florian.csv) |
| [Judge Pack - Season 5](https://fleshandblood.tradingcarddex.com/sets/judge-pack-season-5-card-list) | 7 | [`2024/FAB-Judge-Pack-Season-5.csv`](2024/FAB-Judge-Pack-Season-5.csv) |
| [Prize Wall - Rosetta](https://fleshandblood.tradingcarddex.com/sets/prize-wall-rosetta-card-list) | 9 | [`2024/FAB-Prize-Wall-Rosetta.csv`](2024/FAB-Prize-Wall-Rosetta.csv) |
| [Calling - Rosetta](https://fleshandblood.tradingcarddex.com/sets/calling-rosetta-card-list) | 10 | [`2024/FAB-Calling-Rosetta.csv`](2024/FAB-Calling-Rosetta.csv) |
| [Premier Organized Play - Rosetta](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-rosetta-card-list) | 5 | [`2024/FAB-Premier-Organized-Play-Rosetta.csv`](2024/FAB-Premier-Organized-Play-Rosetta.csv) |
| [Battle Hardened - Rosetta](https://fleshandblood.tradingcarddex.com/sets/battle-hardened-rosetta-card-list) | 3 | [`2024/FAB-Battle-Hardened-Rosetta.csv`](2024/FAB-Battle-Hardened-Rosetta.csv) |
| [Pre-release - Rosetta](https://fleshandblood.tradingcarddex.com/sets/pre-release-rosetta-card-list) | 14 | [`2024/FAB-Pre-release-Rosetta.csv`](2024/FAB-Pre-release-Rosetta.csv) |
| [Gift with Purchase - Rosetta](https://fleshandblood.tradingcarddex.com/sets/gift-with-purchase-rosetta-card-list) | 8 | [`2024/FAB-Gift-with-Purchase-Rosetta.csv`](2024/FAB-Gift-with-Purchase-Rosetta.csv) |
| [Marketing - Alpha Investments Rosetta](https://fleshandblood.tradingcarddex.com/sets/marketing-alpha-investments-rosetta-card-list) | 1 | [`2024/FAB-Marketing-Alpha-Investments-Rosetta.csv`](2024/FAB-Marketing-Alpha-Investments-Rosetta.csv) |
| [Marketing - Dragon Shield Rosetta](https://fleshandblood.tradingcarddex.com/sets/marketing-dragon-shield-rosetta-card-list) | 1 | [`2024/FAB-Marketing-Dragon-Shield-Rosetta.csv`](2024/FAB-Marketing-Dragon-Shield-Rosetta.csv) |
| [Marketing - Preview Partners Rosetta](https://fleshandblood.tradingcarddex.com/sets/marketing-preview-partners-rosetta-card-list) | 1 | [`2024/FAB-Marketing-Preview-Partners-Rosetta.csv`](2024/FAB-Marketing-Preview-Partners-Rosetta.csv) |
| [Marketing - Starcity Games Rosetta](https://fleshandblood.tradingcarddex.com/sets/marketing-starcity-games-rosetta-card-list) | 1 | [`2024/FAB-Marketing-Starcity-Games-Rosetta.csv`](2024/FAB-Marketing-Starcity-Games-Rosetta.csv) |
| [Marketing - Team Covenant Rosetta](https://fleshandblood.tradingcarddex.com/sets/marketing-team-covenant-rosetta-card-list) | 1 | [`2024/FAB-Marketing-Team-Covenant-Rosetta.csv`](2024/FAB-Marketing-Team-Covenant-Rosetta.csv) |
| [Rosetta](https://fleshandblood.tradingcarddex.com/sets/rosetta-card-list) | 485 | [`2024/FAB-Rosetta.csv`](2024/FAB-Rosetta.csv) |
| [Rosetta Blitz Deck - Aurora](https://fleshandblood.tradingcarddex.com/sets/rosetta-blitz-deck-aurora-card-list) | 29 | [`2024/FAB-Rosetta-Blitz-Deck-Aurora.csv`](2024/FAB-Rosetta-Blitz-Deck-Aurora.csv) |
| [Rosetta Blitz Deck - Florian](https://fleshandblood.tradingcarddex.com/sets/rosetta-blitz-deck-florian-card-list) | 29 | [`2024/FAB-Rosetta-Blitz-Deck-Florian.csv`](2024/FAB-Rosetta-Blitz-Deck-Florian.csv) |
| [Rosetta Blitz Deck - Oscilio](https://fleshandblood.tradingcarddex.com/sets/rosetta-blitz-deck-oscilio-card-list) | 29 | [`2024/FAB-Rosetta-Blitz-Deck-Oscilio.csv`](2024/FAB-Rosetta-Blitz-Deck-Oscilio.csv) |
| [Rosetta Blitz Deck - Verdance](https://fleshandblood.tradingcarddex.com/sets/rosetta-blitz-deck-verdance-card-list) | 28 | [`2024/FAB-Rosetta-Blitz-Deck-Verdance.csv`](2024/FAB-Rosetta-Blitz-Deck-Verdance.csv) |
| [Armory - Season 14 Aurora](https://fleshandblood.tradingcarddex.com/sets/armory-season-14-aurora-card-list) | 5 | [`2024/FAB-Armory-Season-14-Aurora.csv`](2024/FAB-Armory-Season-14-Aurora.csv) |
| [Armory Deck - Dash I/O](https://fleshandblood.tradingcarddex.com/sets/armory-deck-dash-i-o-card-list) | 29 | [`2024/FAB-Armory-Deck-Dash-I-O.csv`](2024/FAB-Armory-Deck-Dash-I-O.csv) |
| [Gift with Purchase - Rosetta Archive Pack [JA]](https://fleshandblood.tradingcarddex.com/sets/gift-with-purchase-rosetta-archive-pack-ja--card-list) | 4 | [`2024/FAB-Gift-with-Purchase-Rosetta-Archive-Pack-JA.csv`](2024/FAB-Gift-with-Purchase-Rosetta-Archive-Pack-JA.csv) |
| [ProQuest - Season 6](https://fleshandblood.tradingcarddex.com/sets/proquest-season-6-card-list) | 11 | [`2024/FAB-ProQuest-Season-6.csv`](2024/FAB-ProQuest-Season-6.csv) |
| [Pro Tour Champion Cards - Rosetta](https://fleshandblood.tradingcarddex.com/sets/pro-tour-champion-cards-rosetta-card-list) | 4 | [`2024/FAB-Pro-Tour-Champion-Cards-Rosetta.csv`](2024/FAB-Pro-Tour-Champion-Cards-Rosetta.csv) |
| [5th Anniversary Celebration](https://fleshandblood.tradingcarddex.com/sets/5th-anniversary-celebration-card-list) | 1 | [`2024/FAB-5th-Anniversary-Celebration.csv`](2024/FAB-5th-Anniversary-Celebration.csv) |
| [Armory - Season 14 Oscilio](https://fleshandblood.tradingcarddex.com/sets/armory-season-14-oscilio-card-list) | 5 | [`2024/FAB-Armory-Season-14-Oscilio.csv`](2024/FAB-Armory-Season-14-Oscilio.csv) |
| [Armory Deck Origins - Jarl Vetreiði](https://fleshandblood.tradingcarddex.com/sets/armory-deck-origins-jarl-vetrei-i-card-list) | 34 | [`2024/FAB-Armory-Deck-Origins-Jarl-Vetrei-i.csv`](2024/FAB-Armory-Deck-Origins-Jarl-Vetrei-i.csv) |
| [Skirmish - Season 10](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-10-card-list) | 6 | [`2024/FAB-Skirmish-Season-10.csv`](2024/FAB-Skirmish-Season-10.csv) |
| [Armory - Season 14 Holiday](https://fleshandblood.tradingcarddex.com/sets/armory-season-14-holiday-card-list) | 5 | [`2024/FAB-Armory-Season-14-Holiday.csv`](2024/FAB-Armory-Season-14-Holiday.csv) |
| [Marketing - Content Creators Festive Season](https://fleshandblood.tradingcarddex.com/sets/marketing-content-creators-festive-season-card-list) | 1 | [`2024/FAB-Marketing-Content-Creators-Festive-Season.csv`](2024/FAB-Marketing-Content-Creators-Festive-Season.csv) |
| [Organized Play Support - 2024 Festive Kit](https://fleshandblood.tradingcarddex.com/sets/organized-play-support-2024-festive-kit-card-list) | 20 | [`2024/FAB-Organized-Play-Support-2024-Festive-Kit.csv`](2024/FAB-Organized-Play-Support-2024-Festive-Kit.csv) |

### 2025 (69 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Armory - Season 14 Verdance](https://fleshandblood.tradingcarddex.com/sets/armory-season-14-verdance-card-list) | 5 | [`2025/FAB-Armory-Season-14-Verdance.csv`](2025/FAB-Armory-Season-14-Verdance.csv) |
| [Battle Hardened - The Hunted](https://fleshandblood.tradingcarddex.com/sets/battle-hardened-the-hunted-card-list) | 3 | [`2025/FAB-Battle-Hardened-The-Hunted.csv`](2025/FAB-Battle-Hardened-The-Hunted.csv) |
| [Calling - The Hunted](https://fleshandblood.tradingcarddex.com/sets/calling-the-hunted-card-list) | 11 | [`2025/FAB-Calling-The-Hunted.csv`](2025/FAB-Calling-The-Hunted.csv) |
| [Conventions - The Hunted](https://fleshandblood.tradingcarddex.com/sets/conventions-the-hunted-card-list) | 3 | [`2025/FAB-Conventions-The-Hunted.csv`](2025/FAB-Conventions-The-Hunted.csv) |
| [In-Store Qualifiers - The Hunted](https://fleshandblood.tradingcarddex.com/sets/in-store-qualifiers-the-hunted-card-list) | 10 | [`2025/FAB-In-Store-Qualifiers-The-Hunted.csv`](2025/FAB-In-Store-Qualifiers-The-Hunted.csv) |
| [Judge Pack - Season 6](https://fleshandblood.tradingcarddex.com/sets/judge-pack-season-6-card-list) | 7 | [`2025/FAB-Judge-Pack-Season-6.csv`](2025/FAB-Judge-Pack-Season-6.csv) |
| [Marketing - Alpha Investments The Hunted](https://fleshandblood.tradingcarddex.com/sets/marketing-alpha-investments-the-hunted-card-list) | 1 | [`2025/FAB-Marketing-Alpha-Investments-The-Hunted.csv`](2025/FAB-Marketing-Alpha-Investments-The-Hunted.csv) |
| [Marketing - Collektr The Hunted](https://fleshandblood.tradingcarddex.com/sets/marketing-collektr-the-hunted-card-list) | 1 | [`2025/FAB-Marketing-Collektr-The-Hunted.csv`](2025/FAB-Marketing-Collektr-The-Hunted.csv) |
| [Marketing - Preview Partners The Hunted](https://fleshandblood.tradingcarddex.com/sets/marketing-preview-partners-the-hunted-card-list) | 1 | [`2025/FAB-Marketing-Preview-Partners-The-Hunted.csv`](2025/FAB-Marketing-Preview-Partners-The-Hunted.csv) |
| [Marketing - Starcity Games The Hunted](https://fleshandblood.tradingcarddex.com/sets/marketing-starcity-games-the-hunted-card-list) | 1 | [`2025/FAB-Marketing-Starcity-Games-The-Hunted.csv`](2025/FAB-Marketing-Starcity-Games-The-Hunted.csv) |
| [Marketing - Team Covenant The Hunted](https://fleshandblood.tradingcarddex.com/sets/marketing-team-covenant-the-hunted-card-list) | 1 | [`2025/FAB-Marketing-Team-Covenant-The-Hunted.csv`](2025/FAB-Marketing-Team-Covenant-The-Hunted.csv) |
| [Pre-release - The Hunted](https://fleshandblood.tradingcarddex.com/sets/pre-release-the-hunted-card-list) | 4 | [`2025/FAB-Pre-release-The-Hunted.csv`](2025/FAB-Pre-release-The-Hunted.csv) |
| [Premier Organized Play - The Hunted](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-the-hunted-card-list) | 5 | [`2025/FAB-Premier-Organized-Play-The-Hunted.csv`](2025/FAB-Premier-Organized-Play-The-Hunted.csv) |
| [Prize Wall - The Hunted](https://fleshandblood.tradingcarddex.com/sets/prize-wall-the-hunted-card-list) | 1 | [`2025/FAB-Prize-Wall-The-Hunted.csv`](2025/FAB-Prize-Wall-The-Hunted.csv) |
| [Pro Tour Champion Cards - The Hunted](https://fleshandblood.tradingcarddex.com/sets/pro-tour-champion-cards-the-hunted-card-list) | 6 | [`2025/FAB-Pro-Tour-Champion-Cards-The-Hunted.csv`](2025/FAB-Pro-Tour-Champion-Cards-The-Hunted.csv) |
| [The Hunted](https://fleshandblood.tradingcarddex.com/sets/the-hunted-card-list) | 538 | [`2025/FAB-The-Hunted.csv`](2025/FAB-The-Hunted.csv) |
| [The Hunted Blitz Deck - Arakni](https://fleshandblood.tradingcarddex.com/sets/the-hunted-blitz-deck-arakni-card-list) | 27 | [`2025/FAB-The-Hunted-Blitz-Deck-Arakni.csv`](2025/FAB-The-Hunted-Blitz-Deck-Arakni.csv) |
| [The Hunted Blitz Deck - Arakni, Web of Deceit](https://fleshandblood.tradingcarddex.com/sets/the-hunted-blitz-deck-arakni-web-of-deceit-card-list) | 38 | [`2025/FAB-The-Hunted-Blitz-Deck-Arakni-Web-of-Deceit.csv`](2025/FAB-The-Hunted-Blitz-Deck-Arakni-Web-of-Deceit.csv) |
| [The Hunted Blitz Deck - Cindra](https://fleshandblood.tradingcarddex.com/sets/the-hunted-blitz-deck-cindra-card-list) | 30 | [`2025/FAB-The-Hunted-Blitz-Deck-Cindra.csv`](2025/FAB-The-Hunted-Blitz-Deck-Cindra.csv) |
| [The Hunted Blitz Deck - Fang](https://fleshandblood.tradingcarddex.com/sets/the-hunted-blitz-deck-fang-card-list) | 31 | [`2025/FAB-The-Hunted-Blitz-Deck-Fang.csv`](2025/FAB-The-Hunted-Blitz-Deck-Fang.csv) |
| [World Premiere - The Hunted](https://fleshandblood.tradingcarddex.com/sets/world-premiere-the-hunted-card-list) | 7 | [`2025/FAB-World-Premiere-The-Hunted.csv`](2025/FAB-World-Premiere-The-Hunted.csv) |
| [GEM - Pack 1](https://fleshandblood.tradingcarddex.com/sets/gem-pack-1-card-list) | 54 | [`2025/FAB-GEM-Pack-1.csv`](2025/FAB-GEM-Pack-1.csv) |
| [Armory Deck - Aurora, Shooting Star](https://fleshandblood.tradingcarddex.com/sets/armory-deck-aurora-shooting-star-card-list) | 31 | [`2025/FAB-Armory-Deck-Aurora-Shooting-Star.csv`](2025/FAB-Armory-Deck-Aurora-Shooting-Star.csv) |
| [Skirmish - Season 11](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-11-card-list) | 4 | [`2025/FAB-Skirmish-Season-11.csv`](2025/FAB-Skirmish-Season-11.csv) |
| [Pro Tour - London 2025](https://fleshandblood.tradingcarddex.com/sets/pro-tour-london-2025-card-list) | 1 | [`2025/FAB-Pro-Tour-London-2025.csv`](2025/FAB-Pro-Tour-London-2025.csv) |
| [Armory Deck - Maxx 'The Hype' Nitro](https://fleshandblood.tradingcarddex.com/sets/armory-deck-maxx-the-hype-nitro-card-list) | 30 | [`2025/FAB-Armory-Deck-Maxx-The-Hype-Nitro.csv`](2025/FAB-Armory-Deck-Maxx-The-Hype-Nitro.csv) |
| [ProQuest - Season 7](https://fleshandblood.tradingcarddex.com/sets/proquest-season-7-card-list) | 4 | [`2025/FAB-ProQuest-Season-7.csv`](2025/FAB-ProQuest-Season-7.csv) |
| [Calling - High Seas](https://fleshandblood.tradingcarddex.com/sets/calling-high-seas-card-list) | 8 | [`2025/FAB-Calling-High-Seas.csv`](2025/FAB-Calling-High-Seas.csv) |
| [Armory Deck - Gravy Bones](https://fleshandblood.tradingcarddex.com/sets/armory-deck-gravy-bones-card-list) | 50 | [`2025/FAB-Armory-Deck-Gravy-Bones.csv`](2025/FAB-Armory-Deck-Gravy-Bones.csv) |
| [Battle Hardened - High Seas](https://fleshandblood.tradingcarddex.com/sets/battle-hardened-high-seas-card-list) | 3 | [`2025/FAB-Battle-Hardened-High-Seas.csv`](2025/FAB-Battle-Hardened-High-Seas.csv) |
| [Conventions - High Seas](https://fleshandblood.tradingcarddex.com/sets/conventions-high-seas-card-list) | 3 | [`2025/FAB-Conventions-High-Seas.csv`](2025/FAB-Conventions-High-Seas.csv) |
| [GEM - Pack 2](https://fleshandblood.tradingcarddex.com/sets/gem-pack-2-card-list) | 59 | [`2025/FAB-GEM-Pack-2.csv`](2025/FAB-GEM-Pack-2.csv) |
| [High Seas](https://fleshandblood.tradingcarddex.com/sets/high-seas-card-list) | 476 | [`2025/FAB-High-Seas.csv`](2025/FAB-High-Seas.csv) |
| [High Seas - Treasure Pack](https://fleshandblood.tradingcarddex.com/sets/high-seas-treasure-pack-card-list) | 81 | [`2025/FAB-High-Seas-Treasure-Pack.csv`](2025/FAB-High-Seas-Treasure-Pack.csv) |
| [Judge Pack - Season 7](https://fleshandblood.tradingcarddex.com/sets/judge-pack-season-7-card-list) | 7 | [`2025/FAB-Judge-Pack-Season-7.csv`](2025/FAB-Judge-Pack-Season-7.csv) |
| [Marketing - Alpha Investments High Seas](https://fleshandblood.tradingcarddex.com/sets/marketing-alpha-investments-high-seas-card-list) | 1 | [`2025/FAB-Marketing-Alpha-Investments-High-Seas.csv`](2025/FAB-Marketing-Alpha-Investments-High-Seas.csv) |
| [Marketing - Preview Partners High Seas](https://fleshandblood.tradingcarddex.com/sets/marketing-preview-partners-high-seas-card-list) | 1 | [`2025/FAB-Marketing-Preview-Partners-High-Seas.csv`](2025/FAB-Marketing-Preview-Partners-High-Seas.csv) |
| [Marketing - Project Blue 2025](https://fleshandblood.tradingcarddex.com/sets/marketing-project-blue-2025-card-list) | 1 | [`2025/FAB-Marketing-Project-Blue-2025.csv`](2025/FAB-Marketing-Project-Blue-2025.csv) |
| [Marketing - Starcity Games High Seas](https://fleshandblood.tradingcarddex.com/sets/marketing-starcity-games-high-seas-card-list) | 1 | [`2025/FAB-Marketing-Starcity-Games-High-Seas.csv`](2025/FAB-Marketing-Starcity-Games-High-Seas.csv) |
| [Marketing - Team Covenant High Seas](https://fleshandblood.tradingcarddex.com/sets/marketing-team-covenant-high-seas-card-list) | 1 | [`2025/FAB-Marketing-Team-Covenant-High-Seas.csv`](2025/FAB-Marketing-Team-Covenant-High-Seas.csv) |
| [National Championship - 2025](https://fleshandblood.tradingcarddex.com/sets/national-championship-2025-card-list) | 2 | [`2025/FAB-National-Championship-2025.csv`](2025/FAB-National-Championship-2025.csv) |
| [Pre-release - High Seas](https://fleshandblood.tradingcarddex.com/sets/pre-release-high-seas-card-list) | 9 | [`2025/FAB-Pre-release-High-Seas.csv`](2025/FAB-Pre-release-High-Seas.csv) |
| [Premier Organized Play - High Seas](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-high-seas-card-list) | 4 | [`2025/FAB-Premier-Organized-Play-High-Seas.csv`](2025/FAB-Premier-Organized-Play-High-Seas.csv) |
| [Prize Wall - High Seas](https://fleshandblood.tradingcarddex.com/sets/prize-wall-high-seas-card-list) | 2 | [`2025/FAB-Prize-Wall-High-Seas.csv`](2025/FAB-Prize-Wall-High-Seas.csv) |
| [Pro Tour Champion Cards - High Seas](https://fleshandblood.tradingcarddex.com/sets/pro-tour-champion-cards-high-seas-card-list) | 3 | [`2025/FAB-Pro-Tour-Champion-Cards-High-Seas.csv`](2025/FAB-Pro-Tour-Champion-Cards-High-Seas.csv) |
| [World Premiere - High Seas](https://fleshandblood.tradingcarddex.com/sets/world-premiere-high-seas-card-list) | 10 | [`2025/FAB-World-Premiere-High-Seas.csv`](2025/FAB-World-Premiere-High-Seas.csv) |
| [Armory Deck - Ira, Scarlet Revenger](https://fleshandblood.tradingcarddex.com/sets/armory-deck-ira-scarlet-revenger-card-list) | 27 | [`2025/FAB-Armory-Deck-Ira-Scarlet-Revenger.csv`](2025/FAB-Armory-Deck-Ira-Scarlet-Revenger.csv) |
| [Pro Tour - Singapore 2025](https://fleshandblood.tradingcarddex.com/sets/pro-tour-singapore-2025-card-list) | 3 | [`2025/FAB-Pro-Tour-Singapore-2025.csv`](2025/FAB-Pro-Tour-Singapore-2025.csv) |
| [Armory Deck Legends - Prism Sculptor of Arc Light](https://fleshandblood.tradingcarddex.com/sets/armory-deck-legends-prism-sculptor-of-arc-light-card-list) | 28 | [`2025/FAB-Armory-Deck-Legends-Prism-Sculptor-of-Arc-Light.csv`](2025/FAB-Armory-Deck-Legends-Prism-Sculptor-of-Arc-Light.csv) |
| [Armory Deck Legends - Viserai, Rune Blood](https://fleshandblood.tradingcarddex.com/sets/armory-deck-legends-viserai-rune-blood-card-list) | 30 | [`2025/FAB-Armory-Deck-Legends-Viserai-Rune-Blood.csv`](2025/FAB-Armory-Deck-Legends-Viserai-Rune-Blood.csv) |
| [Road to Nationals - 2025](https://fleshandblood.tradingcarddex.com/sets/road-to-nationals-2025-card-list) | 5 | [`2025/FAB-Road-to-Nationals-2025.csv`](2025/FAB-Road-to-Nationals-2025.csv) |
| [Bravo Demo Deck](https://fleshandblood.tradingcarddex.com/sets/bravo-demo-deck-card-list) | 19 | [`2025/FAB-Bravo-Demo-Deck.csv`](2025/FAB-Bravo-Demo-Deck.csv) |
| [Mastery Pack Guardian](https://fleshandblood.tradingcarddex.com/sets/mastery-pack-guardian-card-list) | 216 | [`2025/FAB-Mastery-Pack-Guardian.csv`](2025/FAB-Mastery-Pack-Guardian.csv) |
| [Smash Palace](https://fleshandblood.tradingcarddex.com/sets/smash-palace-card-list) | 34 | [`2025/FAB-Smash-Palace.csv`](2025/FAB-Smash-Palace.csv) |
| [Skirmish - Season 12](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-12-card-list) | 5 | [`2025/FAB-Skirmish-Season-12.csv`](2025/FAB-Skirmish-Season-12.csv) |
| [Battle Hardened - Mastery Pack Guardian](https://fleshandblood.tradingcarddex.com/sets/battle-hardened-mastery-pack-guardian-card-list) | 2 | [`2025/FAB-Battle-Hardened-Mastery-Pack-Guardian.csv`](2025/FAB-Battle-Hardened-Mastery-Pack-Guardian.csv) |
| [Battle Hardened - Super Slam](https://fleshandblood.tradingcarddex.com/sets/battle-hardened-super-slam-card-list) | 6 | [`2025/FAB-Battle-Hardened-Super-Slam.csv`](2025/FAB-Battle-Hardened-Super-Slam.csv) |
| [Calling - Super Slam](https://fleshandblood.tradingcarddex.com/sets/calling-super-slam-card-list) | 13 | [`2025/FAB-Calling-Super-Slam.csv`](2025/FAB-Calling-Super-Slam.csv) |
| [Pre-release - Super Slam](https://fleshandblood.tradingcarddex.com/sets/pre-release-super-slam-card-list) | 8 | [`2025/FAB-Pre-release-Super-Slam.csv`](2025/FAB-Pre-release-Super-Slam.csv) |
| [ProQuest - Season 8](https://fleshandblood.tradingcarddex.com/sets/proquest-season-8-card-list) | 2 | [`2025/FAB-ProQuest-Season-8.csv`](2025/FAB-ProQuest-Season-8.csv) |
| [Super Slam](https://fleshandblood.tradingcarddex.com/sets/super-slam-card-list) | 71 | [`2025/FAB-Super-Slam.csv`](2025/FAB-Super-Slam.csv) |
| [World Premiere - Super Slam](https://fleshandblood.tradingcarddex.com/sets/world-premiere-super-slam-card-list) | 4 | [`2025/FAB-World-Premiere-Super-Slam.csv`](2025/FAB-World-Premiere-Super-Slam.csv) |
| [GEM - Pack 3](https://fleshandblood.tradingcarddex.com/sets/gem-pack-3-card-list) | 36 | [`2025/FAB-GEM-Pack-3.csv`](2025/FAB-GEM-Pack-3.csv) |
| [Armory Deck - Rhinar, Reckless Rampage](https://fleshandblood.tradingcarddex.com/sets/armory-deck-rhinar-reckless-rampage-card-list) | 30 | [`2025/FAB-Armory-Deck-Rhinar-Reckless-Rampage.csv`](2025/FAB-Armory-Deck-Rhinar-Reckless-Rampage.csv) |
| [Judge Promo](https://fleshandblood.tradingcarddex.com/sets/judge-promo-card-list) | 1 | [`2025/FAB-Judge-Promo.csv`](2025/FAB-Judge-Promo.csv) |
| [World Championship - 2025](https://fleshandblood.tradingcarddex.com/sets/world-championship-2025-card-list) | 5 | [`2025/FAB-World-Championship-2025.csv`](2025/FAB-World-Championship-2025.csv) |
| [Marketing - Black Friday 2025](https://fleshandblood.tradingcarddex.com/sets/marketing-black-friday-2025-card-list) | 10 | [`2025/FAB-Marketing-Black-Friday-2025.csv`](2025/FAB-Marketing-Black-Friday-2025.csv) |
| [Skirmish - Season 13](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-13-card-list) | 4 | [`2025/FAB-Skirmish-Season-13.csv`](2025/FAB-Skirmish-Season-13.csv) |
| [Armory Deck - Arakni, 5L!p3d 7hRu 7h3 cR4X](https://fleshandblood.tradingcarddex.com/sets/armory-deck-arakni-5lp3d-7hru-7h3-cr4x-card-list) | 31 | [`2025/FAB-Armory-Deck-Arakni-5L-p3d-7hRu-7h3-cR4X.csv`](2025/FAB-Armory-Deck-Arakni-5L-p3d-7hRu-7h3-cR4X.csv) |

### 2026 (45 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Calling - Compendium of Rathe](https://fleshandblood.tradingcarddex.com/sets/calling-compendium-of-rathe-card-list) | 6 | [`2026/FAB-Calling-Compendium-of-Rathe.csv`](2026/FAB-Calling-Compendium-of-Rathe.csv) |
| [Compendium of Rathe](https://fleshandblood.tradingcarddex.com/sets/compendium-of-rathe-card-list) | 348 | [`2026/FAB-Compendium-of-Rathe.csv`](2026/FAB-Compendium-of-Rathe.csv) |
| [Compendium of Rathe - Antiquity Pack](https://fleshandblood.tradingcarddex.com/sets/compendium-of-rathe-antiquity-pack-card-list) | 38 | [`2026/FAB-Compendium-of-Rathe-Antiquity-Pack.csv`](2026/FAB-Compendium-of-Rathe-Antiquity-Pack.csv) |
| [GEM - Pack 4](https://fleshandblood.tradingcarddex.com/sets/gem-pack-4-card-list) | 35 | [`2026/FAB-GEM-Pack-4.csv`](2026/FAB-GEM-Pack-4.csv) |
| [Release Celebration - Compendium of Rathe](https://fleshandblood.tradingcarddex.com/sets/release-celebration-compendium-of-rathe-card-list) | 1 | [`2026/FAB-Release-Celebration-Compendium-of-Rathe.csv`](2026/FAB-Release-Celebration-Compendium-of-Rathe.csv) |
| [Silver Age Chapter 1 - Bravo, Flattering Showman](https://fleshandblood.tradingcarddex.com/sets/silver-age-chapter-1-bravo-flattering-showman-card-list) | 36 | [`2026/FAB-Silver-Age-Chapter-1-Bravo-Flattering-Showman.csv`](2026/FAB-Silver-Age-Chapter-1-Bravo-Flattering-Showman.csv) |
| [Silver Age Chapter 1 - Dash](https://fleshandblood.tradingcarddex.com/sets/silver-age-chapter-1-dash-card-list) | 34 | [`2026/FAB-Silver-Age-Chapter-1-Dash.csv`](2026/FAB-Silver-Age-Chapter-1-Dash.csv) |
| [Silver Age Chapter 1 - Iyslander](https://fleshandblood.tradingcarddex.com/sets/silver-age-chapter-1-iyslander-card-list) | 35 | [`2026/FAB-Silver-Age-Chapter-1-Iyslander.csv`](2026/FAB-Silver-Age-Chapter-1-Iyslander.csv) |
| [Silver Age Chapter 1 - Kayo](https://fleshandblood.tradingcarddex.com/sets/silver-age-chapter-1-kayo-card-list) | 36 | [`2026/FAB-Silver-Age-Chapter-1-Kayo.csv`](2026/FAB-Silver-Age-Chapter-1-Kayo.csv) |
| [Silver Age Chapter 1 - Viserai](https://fleshandblood.tradingcarddex.com/sets/silver-age-chapter-1-viserai-card-list) | 34 | [`2026/FAB-Silver-Age-Chapter-1-Viserai.csv`](2026/FAB-Silver-Age-Chapter-1-Viserai.csv) |
| [Silver Age Chapter 2 - Arakni, Web of Deceit](https://fleshandblood.tradingcarddex.com/sets/silver-age-chapter-2-arakni-web-of-deceit-card-list) | 39 | [`2026/FAB-Silver-Age-Chapter-2-Arakni-Web-of-Deceit.csv`](2026/FAB-Silver-Age-Chapter-2-Arakni-Web-of-Deceit.csv) |
| [Silver Age Chapter 2 - Azalea](https://fleshandblood.tradingcarddex.com/sets/silver-age-chapter-2-azalea-card-list) | 36 | [`2026/FAB-Silver-Age-Chapter-2-Azalea.csv`](2026/FAB-Silver-Age-Chapter-2-Azalea.csv) |
| [Silver Age Chapter 2 - Dorinthea](https://fleshandblood.tradingcarddex.com/sets/silver-age-chapter-2-dorinthea-card-list) | 36 | [`2026/FAB-Silver-Age-Chapter-2-Dorinthea.csv`](2026/FAB-Silver-Age-Chapter-2-Dorinthea.csv) |
| [Silver Age Chapter 2 - Enigma](https://fleshandblood.tradingcarddex.com/sets/silver-age-chapter-2-enigma-card-list) | 37 | [`2026/FAB-Silver-Age-Chapter-2-Enigma.csv`](2026/FAB-Silver-Age-Chapter-2-Enigma.csv) |
| [Silver Age Chapter 2 - Fai](https://fleshandblood.tradingcarddex.com/sets/silver-age-chapter-2-fai-card-list) | 37 | [`2026/FAB-Silver-Age-Chapter-2-Fai.csv`](2026/FAB-Silver-Age-Chapter-2-Fai.csv) |
| [Armory Deck - Hala, Bladesaint of the Vow](https://fleshandblood.tradingcarddex.com/sets/armory-deck-hala-bladesaint-of-the-vow-card-list) | 27 | [`2026/FAB-Armory-Deck-Hala-Bladesaint-of-the-Vow.csv`](2026/FAB-Armory-Deck-Hala-Bladesaint-of-the-Vow.csv) |
| [Armory Deck - Zyggy Starlight](https://fleshandblood.tradingcarddex.com/sets/armory-deck-zyggy-starlight-card-list) | 30 | [`2026/FAB-Armory-Deck-Zyggy-Starlight.csv`](2026/FAB-Armory-Deck-Zyggy-Starlight.csv) |
| [Calling - Omens of the Third Age](https://fleshandblood.tradingcarddex.com/sets/calling-omens-of-the-third-age-card-list) | 4 | [`2026/FAB-Calling-Omens-of-the-Third-Age.csv`](2026/FAB-Calling-Omens-of-the-Third-Age.csv) |
| [GEM - Pack 5](https://fleshandblood.tradingcarddex.com/sets/gem-pack-5-card-list) | 43 | [`2026/FAB-GEM-Pack-5.csv`](2026/FAB-GEM-Pack-5.csv) |
| [Omens of the Third Age](https://fleshandblood.tradingcarddex.com/sets/omens-of-the-third-age-card-list) | 260 | [`2026/FAB-Omens-of-the-Third-Age.csv`](2026/FAB-Omens-of-the-Third-Age.csv) |
| [Silver Age Chapter 3 - Blaze, Firemind](https://fleshandblood.tradingcarddex.com/sets/silver-age-chapter-3-blaze-firemind-card-list) | 33 | [`2026/FAB-Silver-Age-Chapter-3-Blaze-Firemind.csv`](2026/FAB-Silver-Age-Chapter-3-Blaze-Firemind.csv) |
| [Silver Age Chapter 3 - Boltyn](https://fleshandblood.tradingcarddex.com/sets/silver-age-chapter-3-boltyn-card-list) | 36 | [`2026/FAB-Silver-Age-Chapter-3-Boltyn.csv`](2026/FAB-Silver-Age-Chapter-3-Boltyn.csv) |
| [Silver Age Chapter 3 - Briar](https://fleshandblood.tradingcarddex.com/sets/silver-age-chapter-3-briar-card-list) | 36 | [`2026/FAB-Silver-Age-Chapter-3-Briar.csv`](2026/FAB-Silver-Age-Chapter-3-Briar.csv) |
| [Silver Age Chapter 3 - Gravy Bones](https://fleshandblood.tradingcarddex.com/sets/silver-age-chapter-3-gravy-bones-card-list) | 35 | [`2026/FAB-Silver-Age-Chapter-3-Gravy-Bones.csv`](2026/FAB-Silver-Age-Chapter-3-Gravy-Bones.csv) |
| [Silver Age Chapter 3 - Lyath Goldmane](https://fleshandblood.tradingcarddex.com/sets/silver-age-chapter-3-lyath-goldmane-card-list) | 35 | [`2026/FAB-Silver-Age-Chapter-3-Lyath-Goldmane.csv`](2026/FAB-Silver-Age-Chapter-3-Lyath-Goldmane.csv) |
| [World Premiere - Omens of the Third Age](https://fleshandblood.tradingcarddex.com/sets/world-premiere-omens-of-the-third-age-card-list) | 4 | [`2026/FAB-World-Premiere-Omens-of-the-Third-Age.csv`](2026/FAB-World-Premiere-Omens-of-the-Third-Age.csv) |
| [National Championship - 2026](https://fleshandblood.tradingcarddex.com/sets/national-championship-2026-card-list) | 2 | [`2026/FAB-National-Championship-2026.csv`](2026/FAB-National-Championship-2026.csv) |
| [Armory Deck - Olympia, Prized Fighter](https://fleshandblood.tradingcarddex.com/sets/armory-deck-olympia-prized-fighter-card-list) | 28 | [`2026/FAB-Armory-Deck-Olympia-Prized-Fighter.csv`](2026/FAB-Armory-Deck-Olympia-Prized-Fighter.csv) |
| [Dorinthea Demo Deck](https://fleshandblood.tradingcarddex.com/sets/dorinthea-demo-deck-card-list) | 16 | [`2026/FAB-Dorinthea-Demo-Deck.csv`](2026/FAB-Dorinthea-Demo-Deck.csv) |
| [Mastery Pack Warrior](https://fleshandblood.tradingcarddex.com/sets/mastery-pack-warrior-card-list) | 156 | [`2026/FAB-Mastery-Pack-Warrior.csv`](2026/FAB-Mastery-Pack-Warrior.csv) |
| [Judge Pack - Usurp the Shadow Throne](https://fleshandblood.tradingcarddex.com/sets/judge-pack-usurp-the-shadow-throne-card-list) | 7 | [`2026/FAB-Judge-Pack-Usurp-the-Shadow-Throne.csv`](2026/FAB-Judge-Pack-Usurp-the-Shadow-Throne.csv) |
| [Armory Deck - Malice, Domina of the Dead](https://fleshandblood.tradingcarddex.com/sets/armory-deck-malice-domina-of-the-dead-card-list) | 30 | [`2026/FAB-Armory-Deck-Malice-Domina-of-the-Dead.csv`](2026/FAB-Armory-Deck-Malice-Domina-of-the-Dead.csv) |
| [Calling - Usurp the Shadow Throne](https://fleshandblood.tradingcarddex.com/sets/calling-usurp-the-shadow-throne-card-list) | 6 | [`2026/FAB-Calling-Usurp-the-Shadow-Throne.csv`](2026/FAB-Calling-Usurp-the-Shadow-Throne.csv) |
| [Silver Age - Prism, Advent of Thrones](https://fleshandblood.tradingcarddex.com/sets/silver-age-prism-advent-of-thrones-card-list) | 33 | [`2026/FAB-Silver-Age-Prism-Advent-of-Thrones.csv`](2026/FAB-Silver-Age-Prism-Advent-of-Thrones.csv) |
| [Silver Age - Viserai, Between Worlds](https://fleshandblood.tradingcarddex.com/sets/silver-age-viserai-between-worlds-card-list) | 35 | [`2026/FAB-Silver-Age-Viserai-Between-Worlds.csv`](2026/FAB-Silver-Age-Viserai-Between-Worlds.csv) |
| [Marketing - Preview Partners Usurp the Shadow Throne](https://fleshandblood.tradingcarddex.com/sets/marketing-preview-partners-usurp-the-shadow-throne-card-list) | 1 | [`2026/FAB-Marketing-Preview-Partners-Usurp-the-Shadow-Throne.csv`](2026/FAB-Marketing-Preview-Partners-Usurp-the-Shadow-Throne.csv) |
| [Usurp the Shadow Throne](https://fleshandblood.tradingcarddex.com/sets/usurp-the-shadow-throne-card-list) | 260 | [`2026/FAB-Usurp-the-Shadow-Throne.csv`](2026/FAB-Usurp-the-Shadow-Throne.csv) |
| [Pro Quest - Season 10 London](https://fleshandblood.tradingcarddex.com/sets/pro-quest-season-10-london-card-list) | 1 | [`2026/FAB-Pro-Quest-Season-10-London.csv`](2026/FAB-Pro-Quest-Season-10-London.csv) |
| [GEM - Pack 6](https://fleshandblood.tradingcarddex.com/sets/gem-pack-6-card-list) | 34 | [`2026/FAB-GEM-Pack-6.csv`](2026/FAB-GEM-Pack-6.csv) |
| [Smash Palace - Chorus of Steel](https://fleshandblood.tradingcarddex.com/sets/smash-palace-chorus-of-steel-card-list) | 12 | [`2026/FAB-Smash-Palace-Chorus-of-Steel.csv`](2026/FAB-Smash-Palace-Chorus-of-Steel.csv) |
| [World Championship - Paris 2026](https://fleshandblood.tradingcarddex.com/sets/world-championship-paris-2026-card-list) | 5 | [`2026/FAB-World-Championship-Paris-2026.csv`](2026/FAB-World-Championship-Paris-2026.csv) |
| [Armory Deck - Dr. Mortimer, Blight of the Pits](https://fleshandblood.tradingcarddex.com/sets/armory-deck-dr-mortimer-blight-of-the-pits-card-list) | 4 | [`2026/FAB-Armory-Deck-Dr-Mortimer-Blight-of-the-Pits.csv`](2026/FAB-Armory-Deck-Dr-Mortimer-Blight-of-the-Pits.csv) |
| [Battlegrounds - Usurp the Shadow Throne](https://fleshandblood.tradingcarddex.com/sets/battlegrounds-usurp-the-shadow-throne-card-list) | 1 | [`2026/FAB-Battlegrounds-Usurp-the-Shadow-Throne.csv`](2026/FAB-Battlegrounds-Usurp-the-Shadow-Throne.csv) |
| [Mastery Pack Assassin](https://fleshandblood.tradingcarddex.com/sets/mastery-pack-assassin-card-list) | 13 | [`2026/FAB-Mastery-Pack-Assassin.csv`](2026/FAB-Mastery-Pack-Assassin.csv) |
| [Skirmish - Season 16](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-16-card-list) | 1 | [`2026/FAB-Skirmish-Season-16.csv`](2026/FAB-Skirmish-Season-16.csv) |

### 2027 (22 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Road to Nationals - 2027](https://fleshandblood.tradingcarddex.com/sets/road-to-nationals-2027-card-list) | 2 | [`2027/FAB-Road-to-Nationals-2027.csv`](2027/FAB-Road-to-Nationals-2027.csv) |
| [Armory Deck - Min, Genius](https://fleshandblood.tradingcarddex.com/sets/armory-deck-min-genius-card-list) | 7 | [`2027/FAB-Armory-Deck-Min-Genius.csv`](2027/FAB-Armory-Deck-Min-Genius.csv) |
| [Silver Age - Mortimer, Living Virus](https://fleshandblood.tradingcarddex.com/sets/silver-age-mortimer-living-virus-card-list) | 4 | [`2027/FAB-Silver-Age-Mortimer-Living-Virus.csv`](2027/FAB-Silver-Age-Mortimer-Living-Virus.csv) |
| [Battlegrounds - Outbreak](https://fleshandblood.tradingcarddex.com/sets/battlegrounds-outbreak-card-list) | 1 | [`2027/FAB-Battlegrounds-Outbreak.csv`](2027/FAB-Battlegrounds-Outbreak.csv) |
| [Calling - Outbreak](https://fleshandblood.tradingcarddex.com/sets/calling-outbreak-card-list) | 7 | [`2027/FAB-Calling-Outbreak.csv`](2027/FAB-Calling-Outbreak.csv) |
| [GEM - Pack 7](https://fleshandblood.tradingcarddex.com/sets/gem-pack-7-card-list) | 1 | [`2027/FAB-GEM-Pack-7.csv`](2027/FAB-GEM-Pack-7.csv) |
| [Premier Organized Play - Outbreak](https://fleshandblood.tradingcarddex.com/sets/premier-organized-play-outbreak-card-list) | 1 | [`2027/FAB-Premier-Organized-Play-Outbreak.csv`](2027/FAB-Premier-Organized-Play-Outbreak.csv) |
| [Sunday Showdown - Outbreak](https://fleshandblood.tradingcarddex.com/sets/sunday-showdown-outbreak-card-list) | 1 | [`2027/FAB-Sunday-Showdown-Outbreak.csv`](2027/FAB-Sunday-Showdown-Outbreak.csv) |
| [Tournament Pack](https://fleshandblood.tradingcarddex.com/sets/tournament-pack-card-list) | 60 | [`2027/FAB-Tournament-Pack.csv`](2027/FAB-Tournament-Pack.csv) |
| [World Premiere - Outbreak](https://fleshandblood.tradingcarddex.com/sets/world-premiere-outbreak-card-list) | 4 | [`2027/FAB-World-Premiere-Outbreak.csv`](2027/FAB-World-Premiere-Outbreak.csv) |
| [Pro Tour - London 2027](https://fleshandblood.tradingcarddex.com/sets/pro-tour-london-2027-card-list) | 1 | [`2027/FAB-Pro-Tour-London-2027.csv`](2027/FAB-Pro-Tour-London-2027.csv) |
| [Mastery Pack Brute](https://fleshandblood.tradingcarddex.com/sets/mastery-pack-brute-card-list) | 9 | [`2027/FAB-Mastery-Pack-Brute.csv`](2027/FAB-Mastery-Pack-Brute.csv) |
| [Skirmish - Season 14](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-14-card-list) | 3 | [`2027/FAB-Skirmish-Season-14.csv`](2027/FAB-Skirmish-Season-14.csv) |
| [Conventions - Omens of the Third Age](https://fleshandblood.tradingcarddex.com/sets/conventions-omens-of-the-third-age-card-list) | 1 | [`2027/FAB-Conventions-Omens-of-the-Third-Age.csv`](2027/FAB-Conventions-Omens-of-the-Third-Age.csv) |
| [Judge Pack - Season 10](https://fleshandblood.tradingcarddex.com/sets/judge-pack-season-10-card-list) | 17 | [`2027/FAB-Judge-Pack-Season-10.csv`](2027/FAB-Judge-Pack-Season-10.csv) |
| [Marketing - GEN CON Omens of the Third Age](https://fleshandblood.tradingcarddex.com/sets/marketing-gen-con-omens-of-the-third-age-card-list) | 3 | [`2027/FAB-Marketing-GEN-CON-Omens-of-the-Third-Age.csv`](2027/FAB-Marketing-GEN-CON-Omens-of-the-Third-Age.csv) |
| [Pre-release - Omens of the Third Age](https://fleshandblood.tradingcarddex.com/sets/pre-release-omens-of-the-third-age-card-list) | 4 | [`2027/FAB-Pre-release-Omens-of-the-Third-Age.csv`](2027/FAB-Pre-release-Omens-of-the-Third-Age.csv) |
| [Prize Wall - Omens of the Third Age](https://fleshandblood.tradingcarddex.com/sets/prize-wall-omens-of-the-third-age-card-list) | 1 | [`2027/FAB-Prize-Wall-Omens-of-the-Third-Age.csv`](2027/FAB-Prize-Wall-Omens-of-the-Third-Age.csv) |
| [Pro Tour - Las Vegas 2026](https://fleshandblood.tradingcarddex.com/sets/pro-tour-las-vegas-2026-card-list) | 1 | [`2027/FAB-Pro-Tour-Las-Vegas-2026.csv`](2027/FAB-Pro-Tour-Las-Vegas-2026.csv) |
| [Pro Tour - Vegas 2026](https://fleshandblood.tradingcarddex.com/sets/pro-tour-vegas-2026-card-list) | 4 | [`2027/FAB-Pro-Tour-Vegas-2026.csv`](2027/FAB-Pro-Tour-Vegas-2026.csv) |
| [Release Celebration - Omens of the Third Age](https://fleshandblood.tradingcarddex.com/sets/release-celebration-omens-of-the-third-age-card-list) | 3 | [`2027/FAB-Release-Celebration-Omens-of-the-Third-Age.csv`](2027/FAB-Release-Celebration-Omens-of-the-Third-Age.csv) |
| [Skirmish - Season 15](https://fleshandblood.tradingcarddex.com/sets/skirmish-season-15-card-list) | 3 | [`2027/FAB-Skirmish-Season-15.csv`](2027/FAB-Skirmish-Season-15.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.

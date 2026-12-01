# Trip Planner

A trip planning skill for Claude and ChatGPT. It plans trips the way an experienced family trip organizer does, with rules that come from real trips with toddlers, big groups and RVs.

**Version 1.4**

## What it does

- **Asks a few questions, then plans.** A weekend away gets up to 5 questions and one reply. A resort vacation gets up to 6 questions and a shortlist. A road trip gets two short rounds and a plan built in stages.
- **Helps pick a destination** when you don't have one, with 3 options that fit your group, dates and budget.
- **Finds the right resort** for an all-inclusive vacation. It shortlists 3 hotels that fit your group and gives one pick. For each one it checks what is really included, the room, the airport transfer, kids' pools and swim-diaper rules, construction, recent reviews and flights that fit check-in and checkout.
- **Checks the season:** weather, closures, permits, holiday crowds and booking deadlines, with sources.
- **Uses realistic drive times.** It shows the map time and how long the leg really takes with stops.
- **Keeps the route calm:** fewer bases, 2 to 3 nights each, light arrival days, naps planned around drives.
- **Builds a tracker** with your itinerary, lodging, budget, bookings, grocery list and packing list.
- **Reviews a plan you already have** and tells you what will break.

It works best for families with kids, multi-family groups and RV trips. For a simple city trip it mostly keeps the plan loose and the budget honest.

## Install

### Claude

Works on every plan, including Free.

1. Download **[trip-planner.zip](trip-planner.zip)** from this page. Keep it zipped.
2. In Claude, open **Customize**, then **Skills**.
3. Click **+**, then **Create skill**, then **Upload a skill**.
4. Choose the zip file.
5. Open a new chat, type `/` and pick **trip-planner** from the list. You can also skip that and just describe your trip. The planner starts on its own when you talk about a trip.
6. Describe your trip: where, when, who's coming, kids' ages and your budget. If you haven't picked a destination, it can help with that too.

### ChatGPT

1. Download **[trip-planner.zip](trip-planner.zip)** from this page. Keep it zipped.
2. Open ChatGPT and go to **Skills**, then **Add**, then **Upload from your computer**, and select the zip.
3. Once it's installed, open a new chat, type `$trip` and select **Trip Planner**.
4. Describe your trip: where, when, who's coming, kids' ages and your budget. If you haven't picked a destination, it can help with that too.

If it doesn't appear, quit and reopen the app, then try again.

### No Skills option, or another AI chat

Use the copy-paste version. It has the same rules as one block of text.

1. Open **[copy-paste-prompt.md](copy-paste-prompt.md)**.
2. Copy all of it.
3. Paste it into a new chat and add your trip at the bottom.

This version has no install. Copy it from here each time and you always have the latest. It doesn't include the tested trip cards or the tracker template, but it links to them.

## Tested trips

Real trips, planned and traveled. Each card has the route, a day outline, what changed on the ground, booking lessons and what it cost. The planner offers them as starting points when your trip matches.

| Trip | When | Who |
|---|---|---|
| [Alaska: Denali, Homer and Seward](trips/alaska-2026-family.md) | 14 nights, August 2026 | 3 adults, kids aged 1.5 and 3.5, rental SUV |
| [Arizona to Yellowstone](trips/southwest-to-yellowstone-2024.md) | 14 nights, spring 2024 | 3 adults and a toddler, rental SUV |
| [Colorado by RV](trips/colorado-2025-rv-group.md) | 16 nights, fall 2025 | About 20 people, 4 RVs and a car |

The cards are snapshots. Prices, opening dates and booking rules change every year, and the planner re-checks them.

## Updates

When a new version is published here, the planner asks you at the start of your next trip whether to update or continue, and gives you this link. To update on Claude or ChatGPT, delete the old skill and upload the new zip.

| Version | Date | What changed |
|---|---|---|
| 1.4 | 2026-12-01 | When a new version is out, you get one tap-to-answer question: update or continue. Intake questions also use tap-to-answer cards where the app has them |
| 1.3 | 2026-12-01 | The update check now always reads a fresh copy, so update notices show up right away |
| 1.2 | 2026-12-01 | New resort mode for all-inclusive vacations: a checked shortlist of 3 hotels with one pick. The update notice now comes before any question |
| 1.1 | 2026-11-30 | Install steps for ChatGPT. The update notice now says how to update |
| 1.0 | 2026-11-30 | First public version |

## Good to know

- **It needs web search** for the season check and for prices. Without it, the planner says so and marks everything as not verified.
- **Prices are estimates with a date.** Flight prices are the roughest number.
- **It cannot see availability** for hotels, rentals or campgrounds. Options are marked "check availability".
- **Plans differ between runs.** Ask it again or push back if a plan doesn't fit.
- **Always confirm bookings, closures and permits on the official site** before you pay.

## Files

| File | What it is |
|---|---|
| `trip-planner.zip` | The skill, ready to upload |
| `copy-paste-prompt.md` | The same rules as one text to paste |
| `SKILL.md` | The skill's instructions |
| `assets/trip-tracker-template.xlsx` | The empty tracker spreadsheet |
| `trips/` | The tested trip cards |
| `VERSION` | The current version number, read by the update check |

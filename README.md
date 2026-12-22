<p align="center">
  <img src="assets/icon.png" alt="Civo icon" width="84" />
</p>

<h1 align="center">Civo</h1>

<p align="center">
  Android contest tracker and companion app for competitive programming.
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.grinch.contestflow">Google Play</a> ·
  <a href="https://play.google.com/apps/testing/com.grinch.contestflow">Closed Testing Opt-in</a> ·
  <a href="https://groups.google.com/g/ivoapps">Tester Group</a> ·
  <a href="https://ivostudio.pages.dev/privacy.html">Privacy Policy</a>
</p>

---

Civo pulls upcoming and live programming contests from 15 direct online judges (plus 80+ more if you add a free CLIST.by API key) into one schedule, calendar, and alarm system. No account or judge login is needed — everything runs on your phone.

> This repo is a public page for app details, screenshots, and issue tracking. The source code is not published here.

## Getting the app (Closed Testing)

Civo is currently in Google Play Closed Testing before its public production release. To install it:

1. Join the Google Group: [ivoapps@googlegroups.com](https://groups.google.com/g/ivoapps)
2. Opt in as a tester: [play.google.com/apps/testing/com.grinch.contestflow](https://play.google.com/apps/testing/com.grinch.contestflow)
3. Download it from [Google Play](https://play.google.com/store/apps/details?id=com.grinch.contestflow)

## Screenshots

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/01-contests.png" width="240" alt="Contest schedule" /><br /><sub>Contests</sub></td>
    <td align="center"><img src="assets/screenshots/02-detail.png" width="240" alt="Contest detail sheet" /><br /><sub>Contest Detail</sub></td>
    <td align="center"><img src="assets/screenshots/03-calendar.png" width="240" alt="Month calendar" /><br /><sub>Calendar</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/04-judges.png" width="240" alt="Supported CP judges" /><br /><sub>CP Judges & Sync</sub></td>
    <td align="center"><img src="assets/screenshots/05-profiles.png" width="240" alt="Public handles and tracked contests" /><br /><sub>Profiles</sub></td>
    <td align="center"><img src="assets/screenshots/06-settings.png" width="240" alt="App settings" /><br /><sub>Settings</sub></td>
  </tr>
</table>

## Features

**Schedule & calendar**
- Live countdowns and progress bars for running rounds
- Groups contests into Live now, Today, Tomorrow, This week, Later, and an optional Recently finished section for upsolving
- Search by contest name, filter by judge or duration (≤ 3h / > 3h), and sort by start time, duration, or judge
- Full-month calendar with color-coded judge dots and a per-day agenda
- Home screen widget for upcoming rounds, plus offline caching when you lose signal

**Reminders & calendar export**
- Native Android alarms that survive app kills, device reboots, and timezone changes
- Pick one or multiple reminder lead times (5m, 10m, 15m, 30m, 1h, 2h, 1d), restrict alerts to Tracked contests only, or enable a daily digest
- Add any round to your phone's calendar with no calendar permissions needed, or export tracked contests as an `.ics` file
- Register in one tap via Chrome Custom Tabs using your browser's existing signed-in session

**Public handles & Pro tools**
- Link public handles for Codeforces, AtCoder, CodeChef, LeetCode, and DMOJ (no passwords required) to see ratings and automatic "Rated for you" division badges
- Civo Pro adds rating history graphs, an Elo rating delta predictor, a friend and rival leaderboard, a Codeforces upsolve queue, overlap conflict detection, virtual contest scheduling, automatic device calendar sync, and encrypted local backup/restore
- Free users can also unlock a 24-hour Pro preview pass inside the app

**Appearance & tablets**
- Follows Material You wallpaper colors, with light, dark, and pure black AMOLED themes
- Custom accent colors, card corner roundness, font choices, and 6 launcher icon styles
- Adaptive navigation rail layout for 7-inch and 10-inch Android tablets

## Supported judges

Seven judges are enabled by default and eight more can be turned on in Settings:

| Judge | Default | Public handle & ratings |
| --- | --- | --- |
| Codeforces | Yes | Yes |
| AtCoder | Yes | Yes |
| CodeChef | Yes | Yes |
| LeetCode | Yes | Yes |
| HackerRank | Yes | No |
| HackerEarth | Yes | No |
| GeeksforGeeks | Yes | No |
| TopCoder | Optional | No |
| DMOJ | Optional | Yes |
| Kattis | Optional | No |
| Yukicoder | Optional | No |
| Toph | Optional | No |
| Code360 | Optional | No |
| Luogu | Optional | No |
| Codeforces Gym | Optional | No |

If you want more platforms (ICPC, Meta Hacker Cup, USACO, SPOJ, VJudge, LightOJ, and 80+ others), you can paste a free API key from [CLIST.by](https://clist.by) in **Settings -> CP Judges & Sync** and Civo will deduplicate them against the direct feeds.

## Bug reports & feedback

If a judge stops syncing, a contest time looks off, or a reminder doesn't fire, open an issue in this repository and include the judge name, contest title (if relevant), and your Android version.

## Disclaimer

Civo is an independent app and is not affiliated with, endorsed by, or connected to Codeforces, AtCoder, CodeChef, LeetCode, CLIST.by, or any other online judge listed above.

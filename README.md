# Hi, I'm Tobi Sanni

Engineer, AI developer and futures trader. I build my own trading software, and I build it by directing teams of AI coding agents.

Most of my code is private for now. Here is what it does.

## Showcase

ChartMason and TickMason are the tools I use for my own trading, and because I build them, I can change anything in them.

**ChartMason replaying the NQ New York open on 5-second bars** ([on X](https://x.com/Tobilobatrades/status/2127771939884113942))

![ChartMason replaying the NQ New York open on 5-second bars](media/chartmason-5s-replay.gif)

**Four charts in sync (NQ, ES, MNQ, MES) through the Nov 18 open** ([on X](https://x.com/Tobilobatrades/status/2127767013913432523))

![Four ChartMason charts replaying the Nov 18 open in sync](media/chartmason-4-charts.gif)

## ChartMason: my own charting platform

A desktop charting app for futures (NQ, ES, MNQ, MES), built for my day-to-day work. It runs on my own market data.

- **15+ years of tick history**, with seconds-level detail back to 2010, plus live minute bars from TradeStation's market-data API (read only)
- **Charts down to 5 seconds**, with up to four charts side by side that stay in sync (symbol, timeframe, crosshair, time range)
- **Bar replay** that steps as small as 5 seconds and never shows a bar from the future, including inside indicators
- **Drawing tools** (trend lines, Fibonacci, rectangles, long and short positions with risk/reward) and stay in step across windows within a second
- **My own indicators**, ported from Pine Script
- **Alerts** on price, indicators and economic news, sent to Windows and to my phone
- **A phone layout** for checking charts away from my desk

Charting only. It has no way to place an order.

## TickMason: one desktop app for placing futures trades

A desktop execution app that sends one trade to more than one broker or prop-firm account at the same time, sized once.

- **Entry and protective stop go out together** on every route
- **The broker is the source of truth.** If a reply is lost or the app restarts, it reads the broker before doing anything else
- **It never resends an order it isn't sure about.** Unclear results lock the trade until the broker's records confirm what happened
- Routes for TradeStation and Topstep, with more brokers in progress

## ENIGMA: research and automation for my trading

A research system that turns my discretionary trading rules into code, tests them against years of tick data, and runs them as a trading bot under my supervision, with a manual arm/disarm switch.

## How I build

I work with AI coding agents (Claude and Codex) and act as the lead: I set the goal, the agents write the code, and checks decide what gets merged.

- **About 3,000 commits since October 2026**, almost all written by agents I direct
- **Rules enforced in code, not just written down.** Hooks block an agent from breaking a workflow rule before it can happen
- **Tests run after every commit**, and every change is checked before it reaches the main branch
- **Safety first for anything that touches money:** paper and practice accounts for agents, and a hard line on what they may never do

## Find me

- X: [@Tobilobatrades](https://x.com/Tobilobatrades)

# Emberfall — Duel of the Ashen Court

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/taekwonayala806-design/emberfall-card-game/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/taekwonayala806-design/emberfall-card-game/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

Built for make.fun's [Make the best card game](https://make.fun/bounty/best-card-game-20261218-0000) bounty.

An original, fully offline card-duel game for desktop Chrome. One HTML
file, no build step, no network requests, no external assets.

![Title screen](screenshots/01-title.jpg)
![Mid-match](screenshots/02-gameplay.jpg)

## The game

You are the **Ember Knight**, carrying the last ember of a fallen court.
Across the felt sits **The Ash Warden**, who banked every hearth to grey.
You each start at **30 life** with a shuffled 30-card deck and a 5-card
hand.

- **Energy** starts at 3, grows by 1 each round (max 6), and refills
  every turn. Each card shows its energy cost in the teal gem (top-left)
  and its power in the ember shield (top-right).
- **Play cards** by clicking them or pressing **1–7**. **Space** ends
  your turn; the Warden then plays his own cards one by one. **R**
  restarts the duel.
- **Strikes** (♠/♣) deal damage, **Guards** (♦) grant Shield that
  absorbs damage before life is lost, **Mends** (♥) heal, and **Arcana**
  (✦) bend the rules — *Nova Heart* deals 8 and heals 8, *Phoenix Oath*
  heals and draws, *Funeral Pyre* ends arguments at 11.
- You draw a card each turn (hand limit 7). An empty deck causes 2
  fatigue damage per draw, so every duel ends.
- **Win** by reducing the Warden to 0 life; **lose** if your ember goes
  out first. The end screen shows rounds, life remaining, and cards
  played.

The Warden's AI looks for lethal, heals when hurt, shields when
threatened, and otherwise plays its best-value affordable cards — with a
little seeded randomness so no two duels play out identically.

## How to play

Open `game/index.html` in desktop Chrome (double-click works — it is
fully offline). Keyboard and mouse are both supported.

Reproducible demo states for screenshots and QA (append to the URL):
`#title`, `#play` (seeded mid-match, both hands and life totals
visible), `#win`, `#lose`, and `#test` (runs 200 AI-vs-AI self-test
games and writes the result into the page).

## Structure

```
.
├── game/
│   └── index.html     # the whole game: inline CSS + JS, zero dependencies
│       ├── CARD_POOL   # 12 original cards: cost, power, suit, effects
│       ├── logic       # seeded RNG (mulberry32), decks, damage/shield/heal,
│       │              # draw + fatigue, turn/energy progression, AI
│       ├── rendering   # DOM cards, life/energy bars, fanned hands, log,
│       │              # floating damage numbers, title/win/lose overlays
│       └── demo states # #title/#play/#win/#lose screenshots, #test self-test
├── main.ts            # Node 22 entry: copies game/ + screenshots/, writes dossier
├── vendor/
│   └── makefun-game.ts  # kit library, copied unchanged
├── screenshots/       # 01-title, 02-gameplay, 03-win, 04-lose
├── LICENSE            # MIT
└── README.md
```

All names, cards, art (CSS gradients + Unicode glyphs), and rules are
original to this entry.

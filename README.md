# Price Is Right

Party price-guessing show: a big-screen display (`/`) plus phone handsets (`/play`).

## Run locally
```
npm install
npm start
```

## Railway variables
- `HOST_PIN` - optional. Leave it unset for no PIN: the host screen (`/`) is trusted automatically. Set it to require a PIN.
- `DATA_DIR` - persistent volume path (e.g. `/data`). Rounds you edit in the host editor are saved here, so they
  survive deploys and are shared by everyone using the show.
- `BRAVE_API_KEY` - optional. Without it, "Find photo" uses free Wikimedia Commons images and "Suggest" price lookups are off. With a key (brave.com/search/api, Search plan) photos come from Brave image search and "Suggest" works.
- `PUBLIC_URL` - public URL used for the QR code, e.g. `https://tpir.up.railway.app`.

## Host controls
- **Space** (or a clicker: Right arrow / Page Down / `.`) always runs the next step: Start game -> Lock bids -> Reveal price -> Show scores -> Next round -> ... -> Reveal board -> New game. The big toolbar button shows what it will do.
- `S` guesses, `Q` join code, `F` fullscreen, `M` fades sound out and pauses the music, press again to resume and fade in (on the host-name page, `M` plays or stops the waiting music, which is off by default); `-` / `=` lower and raise the volume (10 steps); **hold `N`** to mute while it is held. The gear opens Settings (rounds, show text, players, session). **Reset session** at the top of Settings issues a new room code and disconnects every player.
- Players join with the QR, `yourdomain/ABC`, or by typing the 3-letter room code on `/play`.

## Xmas special
The fourth game set is a Christmas special (five rounds, Christmas theme, festive artwork). Pick it in Settings and press Play this set. The prices in `sets/xmas.json` are estimates, so check them before the show. Sleigh bells (`bells.mp3`, extracted from a supplied clip at 1.32x speed) loop over the title page and play at the start of every round (full level for 3 seconds, then fade to silence), in the Christmas theme only. In Settings the rounds and prices are blurred until you press Show rounds, so the audience cannot see what is coming.

## Restoring a set from git
A set file in `sets/` can carry a `restoreToken`. If the saved copy on the volume does not carry the same token, the next start backs it up (`backup-<set>-<time>.json` in the sets folder) and uses the file from git instead; edits saved afterwards are kept. Change the token to push a restore again.

## Game styles
Settings > Show has five looks: Sunburst, Velvet studio, Wood-grain TV, Disco floor and Christmas. The choice restyles the whole game (welcome card, title, rounds, price reveal, results, final board and the phones), previews live behind the settings window and is saved per game set (`theme` in the set JSON). Styles live in `public/css/themes.css`; each theme is a block of colour/font tokens (`--t-*`) plus a little decoration.

## Effects
The price reveal, the round results table and the final winner fire party cannons from both bottom corners (confetti, ribbons, stars, dots), plus streamers, star bursts and fireworks, in the colours of the current theme. The winner screen keeps firing every few seconds. Effects are skipped for visitors who prefer reduced motion.

## Auto-reset
Five minutes after the final leaderboard appears, the game starts a fresh session by itself (new room code, players cleared) and the host screen returns to the host name page. The toolbar shows the countdown. Set `AUTO_RESET_MINUTES` to change the time, or `0` to turn it off.

## Lobby and results layout
The lobby player list and the round results table switch to two columns from 5 players and three columns from 19, so they rarely need scrolling. Results show a rank number for each player and keep reading order down the left column, then the right.

## Title logo
The front page shows the Price Is Right logo (`public/img/logo.webp`, transparent background) on every theme, with the host's name above it. Replace that file to change the logo.

## Host name
The host name typed on the welcome card is session state (cleared by Reset session). It fills `{host}` (Neil's) and `{name}` (Neil) in round titles and the tagline, and the show title unless the set has its own Show name.

## Game sets
There are three sets (Default, Set 2, Set 3). The pristine version of each lives in git in `sets/<id>.json`.
Edits made in the settings console are saved to the data volume (`$DATA_DIR/sets/<id>.json`), so they survive deploys
without touching git. **Reset to original** deletes the saved copy. To make an edited set the new baseline, use
**Export this set** and commit the downloaded file over `sets/<id>.json`. The set you press *Play this set* on
is remembered across restarts. Switching is only allowed from the title screen.

## Photo search and price suggestions
In a round, type the item and press **Find photo** for three web photos (**Show others** for more; the chosen one is copied to
`$DATA_DIR/uploads`). **Suggest** lists prices found in web search results with their website; pick one or type your own.
Source is always typed by you.

## Notes
- Host actions need a host token. With no `HOST_PIN`, the big-screen page fetches it automatically; the `/play` phone page never does.
- Bids are hidden from other phones until the host locks bids.
- A show session resets after 3 hours of inactivity (never mid-game).
- `data/default.json` seeds the rounds on first run; later edits live in `$DATA_DIR/settings.json`.

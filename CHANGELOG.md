# Changelog

All notable changes to this project will be documented in this file.

## [1.7.2] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.7.1] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: thick lines from the Display setting reach
  more boards, the board zoom keeps clue bands on every side, and board
  refreshes go through the screen.

## [1.7.0] - 2026-12-09

### Added
- Thick grid lines from the shared Display setting (title-bar menu →
  Display) also thicken this board's own grid lines.
- Records (menu → Records): puzzles solved per size and level, and the streak
  of days with a puzzle solved. A puzzle solved with a hint or with the
  solution shown does not count. A Daily Challenge solved is reported to the
  Dashboard, which marks it done on the solve rather than on launch.

### Changed
- Picks up game-common 1.24.0: the shared Display setting (larger text,
  thicker grid lines, landscape controls on the left), Records and Daily
  Challenge solves, board zoom where cells are small.


## [1.6.10] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.6.9] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.6.8] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.6.7] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [1.6.6] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.6.5] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.6.4] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.6.3] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.6.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.6.1] - 2026-11-04

### Fixed
- Two-digit clues (10 and more, possible from 6×6) spilled over the cell's
  left edge: the number size is now chosen for the widest clue on the board.
- README screenshot regenerated from the current generator (the old one
  still showed the always-black border of 1.5.x).

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.6.0] - 2026-11-04

### Changed
- Difficulty levels now really differ. Puzzles are built by starting from a
  fully numbered grid and removing numbers one by one, keeping a removal
  only if the grid can still be solved by pure reasoning. Easy keeps about
  80 % of the white cells numbered, Medium about 60 %, Hard about 40 %
  (before, Hard ended up with almost every white cell numbered, like
  Medium).
- No guessing needed at any level: every puzzle can be finished with the
  number rays, the 2×2 rule and "this cell can no longer join its colour".
  Hard may also need bottlenecks: a cell that must stay white (or black)
  because changing it would split the cave in two, or cut black cells
  off from the edge.
- The cave can now reach the edge of the grid, so the border is no longer
  always black.
- All puzzles differ from 1.5.x for the same seed (Daily Challenge
  included); generation still takes at most a few hundredths of a second
  on a desktop (well under a second on a Kobo).

### Fixed
- The uniqueness check required all black cells to form one single group,
  which is stricter than the rules shown in the game (each black cell only
  has to reach the edge). Some puzzles (up to about 1 in 8 at 6×6) could
  therefore be solved in a second way that the game rejected.

## [1.5.0] - 2026-11-04

### Changed
- Much faster puzzle generation: an 8×8 Hard grid took up to 9 s on a
  desktop (minutes on an e-reader); it now takes a few hundredths of a
  second (about a second at worst on a Kobo). The uniqueness check now
  deduces forced cells (clue rays, 2×2 blocks, connectivity) instead of
  trying cell after cell.
- A "Generating puzzle…" bar appears if generation still takes a moment
  (needs game-common 1.12.0).

### Fixed
- The uniqueness check missed the 2×2 rule for the cell that completed the
  block, so it counted some rule-breaking grids as extra solutions and
  threw away puzzles that were in fact unique. Some puzzles therefore
  differ from 1.4.x for the same seed (Daily Challenge included); every
  puzzle is still checked to have exactly one solution.

## [1.4.3] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.4.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.4.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.4.0] - 2026-10-30

### Added
- "Daily Challenge" in the menu, right after "New game": today's puzzle at
  your size and difficulty, the same grid for everyone playing it today.
  Needs game-common 1.7.0.

## [1.3.0] - 2026-10-30

### Changed
- Redesigned play screen: the board fills the room the controls leave, with a
  full-width Check/Hint/Clear bar.
- The status line reads "7×7 · Medium · Shaded: 12" (it used to give only the
  shaded count) and wraps in landscape.
- Title-bar menu: "Size: 7×7" instead of "Size: 7", and "Difficulty: Medium"
  instead of "Diff: Medium".
- Once the cave is solved, the action bar shows "New game" in place of its
  buttons.

### Fixed
- The closing right and bottom grid lines were drawn past the board's edge.
- Digits overflowed their cells: game-common's font fit accepted every size,
  then DPI scaled it up again. They now fit their cell on every screen.
- An applied Hint no longer wipes the saved game (game-common saved it as
  nil). When a hint fills the last cell, the status now shows the win message.

## [1.2.2] - 2026-10-07

### Fixed
- The Tools menu entry is translated again. `main.lua` took `_` from
  KOReader's `gettext`, which knows nothing of this plugin's strings, so the
  menu label stayed English while the game's own screen, which goes through
  `i18n`, was translated. `_` now comes from `i18n` here too.

## [1.2.1] - 2026-10-01

### Fixed
- Picks up game-common v1.5.0. Play statistics were recorded under a key no
  tool could match: `ReaderUI`/`FileManager:registerModule()` rewrite a plugin
  instance's `name` to `reader<id>` / `filemanager<id>` right after it is
  built, so this game's sessions were split across two rows and neither
  carried its plugin id. Rows written under the old keys are merged back on
  first read. The same release brings the `stopPlugin()` /
  `deletePluginSettings()` hooks KOReader 2026.07 calls when a plugin is
  deleted from the device (PR #15240).

  No change to this plugin's own code -- it inherits all of it from the
  shared library.

## [1.2.0] - 2026-09-30

### Added
- **Hint** button. Two taps, not one: the first says which cell is about to
  give, the second acts on it -- a player who is told where to look usually
  finds the rest themselves, and only pays for the full reveal if they want
  it. A cell that contradicts the solution is always reported before a fresh
  one is revealed, and on a mistake the hint empties the cell rather than
  solving it.

## [1.1.7] - 2026-07-28

### Fixed
- Generated puzzles had no uniqueness verification at all — measured as
  low as 0 in 10 puzzles actually having a unique solution at some
  size/difficulty combinations. Added a uniqueness solver and reworked
  generation to verify each puzzle before accepting it. 6×6 puzzles are
  now guaranteed unique at every difficulty; medium difficulty at 7×7 and
  8×8 is a documented partial improvement (see README).

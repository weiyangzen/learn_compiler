# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/beep.c

## Purpose
`beep.c` implements the audible and visual alert functions for the vendored PDCurses library. It either delegates to a platform bell hook or simulates a screen flash by toggling reverse-video bits across the current screen image.

## Important APIs/Data Structures
- `beep(void)`: high-level alert entry point.
- `flash(void)`: visual fallback/implementation.
- Uses global state:
  - `SP->audible` to choose audible vs visual behavior
  - `curscr`, `LINES`, `COLS`
- Backend hook `PDC_beep()` and timing helper `napms()`.

## Control Flow
`beep` first checks that curses has been initialized (`SP` non-null). If the screen is configured as audible, it calls `PDC_beep`; otherwise it calls `flash`. `flash` requires `curscr`; it loops twice over every cell on the current screen image, XORing `A_REVERSE`, refreshing `curscr`, sleeping `50ms` between phases, and thus producing invert-then-restore behavior.

## Dependencies
- `curspriv.h`
- `PDC_beep`, `wrefresh`, `napms`

## Integration Points
- User-facing curses applications call `beep`/`flash` through the standard API.
- The actual bell sound is backend-specific through `PDC_beep`.

## Risks
- `flash` mutates the live `curscr` buffer in place; if refresh or concurrent screen assumptions fail, the visual state could be left inverted.
- The operation is O(`LINES * COLS`), which is acceptable for alerts but not cheap on large buffers.
- Behavior depends on initialization state and global screen pointers.

## Test/Build Signals
- The file has clear state guards for pre-initscr error cases.
- Runtime tests are mostly behavioral/manual: audible path dispatch, visual inversion and restoration, and non-crashing behavior before initialization.

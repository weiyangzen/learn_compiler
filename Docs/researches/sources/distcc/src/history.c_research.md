# Research: sources/distcc/src/history.c

## Purpose
- Supplies the fixed-length phase-history buffer used by the monitoring UI to visualize recent task state changes.

## Important APIs/Data Structures
- Exports `dcc_history_push` and `dcc_history_new`.
- Operates on `struct dcc_history`, declared in `mon.h`, which stores a circular buffer of `enum dcc_phase`.

## Control Flow
- `dcc_history_new` allocates the history object and initializes its phase buffer to idle/default values.
- `dcc_history_push` advances the ring index modulo the configured length and writes the newest phase into place.

## Dependencies
- Depends on `mon.h` for the struct layout and phase enum.
- Uses `malloc` and trace logging for allocation failures.

## Integration Points
- Consumed directly by `mon-gnome.c` to maintain per-row history for the graphical monitor.
- The implementation is intentionally generic enough for any monitor that wants short-term phase history.

## Risks
- Manual allocation means callers must free associated history objects when UI rows disappear.
- Buffer length is fixed at creation time, so history depth is not adaptive.

## Test/Build Signals
- Small, deterministic module well suited to focused unit tests.
- The existence of a separate file for this logic suggests the ring behavior matters to monitor correctness.

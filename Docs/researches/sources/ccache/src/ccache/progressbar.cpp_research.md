# Research: sources/ccache/src/ccache/progressbar.cpp
## Purpose
Implements a terminal-only progress bar for long-running maintenance operations like cleanup, clearing, recompression, and scanning.

## Important APIs/Data Structures
- `ProgressBar::ProgressBar(const std::string& header)` and `update(double value)`.
- Internal helper `get_terminal_width` probes terminal width differently on Windows and POSIX.

## Control Flow
- Construction caches header, width, and terminal capability, then renders the initial `0.0` state.
- `update` exits early when stdout is not a terminal or when the quantized progress value has not changed.
- Rendering chooses between a simple percentage and a full bar depending on available width, then flushes stdout.

## Dependencies
- Depends on assertions, formatting helpers, Win32/POSIX terminal APIs, mutexes, and `isatty`.

## Integration Points
- `mainoptions.cpp` uses it for visible progress during cache maintenance commands.

## Risks
- Terminal width probing is not error-checked aggressively; odd terminals could yield narrow or zero widths.
- The display logic quantizes to tenths of a percent, which is fine for UX but means many frequent updates are intentionally coalesced.

## Test/Build Signals
- Platform guards and tty-dependent behavior suggest manual/integration testing matters more than pure unit tests.

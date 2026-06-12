# Research: sources/gcc/gcc/m2/gm2-gcc/m2color.cc

## Purpose
`m2color.cc` is a thin adapter from GM2 bridge code to GCC’s diagnostic colorization utilities. It exposes C-callable wrappers around GCC color start/stop helpers and quote glyphs.

## Important APIs/Data Structures
- Wrappers: `m2color_colorize_start`, `m2color_colorize_stop`, `m2color_open_quote`, `m2color_close_quote`.
- Lifecycle stubs: `_M2_m2color_init`, `_M2_m2color_finish`.
- No local data structures; it forwards to GCC globals/functions from `diagnostics/color.h`.

## Control Flow
Each wrapper is a single-step forwarder:
1. Receive GM2-friendly scalar/pointer arguments.
2. Call the corresponding GCC color utility.
3. `const_cast` the returned string where needed and hand it back.
The init and finish functions are intentionally empty, serving ABI consistency rather than behavior.

## Dependencies
- Includes `m2color.h`, `gcc-consolidation.h`, and `diagnostics/color.h`.
- Depends on GCC-provided `colorize_start`, `colorize_stop`, `open_quote`, and `close_quote`.

## Integration Points
- Used by GM2 diagnostic formatting code that wants GCC-consistent coloring and quotation marks.
- The empty init/finish hooks fit the GM2 runtime convention where modules often export lifecycle functions even when no state is required.

## Risks
- Returns pointers to GCC-managed strings, so callers must not assume ownership.
- `const_cast` removes const qualification for compatibility, which can hide accidental mutation bugs.

## Test/Build Signals
- Build signal: must compile against GCC diagnostic color APIs.
- Useful runtime tests include colored and non-colored output paths plus UTF-8 quote behavior on supporting hosts.

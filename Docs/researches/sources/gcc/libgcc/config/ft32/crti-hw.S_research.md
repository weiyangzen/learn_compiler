# Research: sources/gcc/libgcc/config/ft32/crti-hw.S

## Purpose
This file is the FT32 hardware-oriented startup object. It defines the program entry point, exit hook, vector table, and low-level exception/termination scaffolding.

## Important APIs/Data Structures
- Exports `_start`, `_exithook`, `_exit`, `nullvector`, `vector_table`, and `__gxx_personality_sj0`.
- Contains the interrupt/vector table and low-level startup sequencing expected by FT32 environments.

## Control Flow
- Startup begins at `_start`, sets up the runtime environment, and eventually transfers control to higher-level code.
- `_exit` and `_exithook` provide termination paths.
- The vector table and `nullvector` define default exception/interrupt targets.

## Dependencies
- Depends on FT32 hardware/runtime conventions and linker placement.

## Integration Points
- This is the most hardware-facing FT32 file in the set and underpins startup, vectors, and exception personality entry wiring.

## Risks
- Vector layout and startup sequencing are extremely platform-specific; small changes can brick execution immediately.
- Because the file is foundational, failures manifest before higher-level diagnostics are available.

## Test/Build Signals
- Boot/startup tests, vector dispatch, and termination-path tests are the real validation signals.

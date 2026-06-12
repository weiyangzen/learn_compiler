# Research: sources/gcc/libgcc/config/m68k/crti.S

## Purpose
This file supplies the opening prologues for the m68k `.init` and `.fini` sections so later startup objects can insert constructor and destructor bodies inside a normal function frame.

## Important APIs/Data Structures
- It defines `_init` and `_fini` as global function symbols.
- Both entry points use `linkw %fp,#0` to establish an empty frame.

## Control Flow
- When linked at the front of the crt sequence, `_init` creates the frame that subsequent `.init` contributions inherit.
- The `.fini` half does the same for finalization code.

## Dependencies
- The implementation depends on m68k frame-pointer conventions and on `crtn.S` to provide matching epilogues.
- It is ELF-oriented startup glue, not a standalone callable library feature.

## Integration Points
- GCC and the system linker use this object before crtbegin/crtend content so constructor/destructor sequences form well-structured callable fragments.
- It supports both C++/Java static initialization and exception-handling startup requirements through the conventional crt pipeline.

## Risks
- The file assumes `%fp`-based framing and will need adjustment if the ABI or startup sequence changes.
- Startup bugs here tend to break every program on the target, not just isolated arithmetic helpers.

## Test/Build Signals
- The main signal is successful startup/shutdown of m68k executables with static initialization.
- Link-order issues are also an important build signal because this file only works when paired correctly with other crt objects.

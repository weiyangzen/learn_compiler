# Research: sources/gcc/libgcc/config/arc/crti.S

## Purpose
This file emits the opening half of ARC `.init` and `.fini` startup code.

## Important APIs/Data Structures
It defines `_init` and `_fini`, emits an RF16-safe object attribute when needed, and saves `blink` with `push_s`.

## Control Flow
The file opens `.init` and `.fini`, emits a placeholder word, defines each symbol, and pushes `blink`. `crtn.S` provides the matching epilogue.

## Dependencies
It depends on ARC assembler support and on `Makefile.in` choosing `config/arc/crti.S` as the startup source when `cpu_type` is `arc`.

## Integration Points
This is the ARC analogue of the AArch64 `crti.S` startup prologue object.

## Risks
It must stay paired with `crtn.S`, and the RF16 attribute must stay correct for tools that rely on it.

## Test/Build Signals
Build signals are successful preprocessing/assembly into `crti$(objext)` and correct preservation of `blink` across `.init`/`.fini` bodies.

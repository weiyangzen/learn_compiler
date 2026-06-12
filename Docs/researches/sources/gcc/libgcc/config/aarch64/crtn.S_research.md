# Research: sources/gcc/libgcc/config/aarch64/crtn.S

## Purpose
This file provides the closing half of the AArch64 `.init` and `.fini` routines, undoing the frame setup emitted by `crti.S` and returning control.

## Important APIs/Data Structures
It defines the local `FUNC_END` macro, which restores the saved callee-saved pairs and returns. The file contributes trailing code to the `.init` and `.fini` sections rather than standalone named functions.

## Control Flow
The emitted epilogue restores `x19` through `x30` in reverse order and then executes `ret` for both `.init` and `.fini`.

## Dependencies
It depends on `aarch64-asm.h` and on the matching save layout defined in `crti.S`. `libgcc/Makefile.in` contains the rule that compiles it as `crtn$(objext)`.

## Integration Points
Together with `crti.S`, this file wraps any user or runtime code placed into `.init` and `.fini`.

## Risks
Any mismatch with `crti.S` will break process startup or finalization. The file intentionally avoids optimized return sequences to keep the contract simple and maintainable.

## Test/Build Signals
Expected signals are successful assembly through the startup-object rules and correct paired entry/exit behavior of `.init`/`.fini` sections in linked binaries.

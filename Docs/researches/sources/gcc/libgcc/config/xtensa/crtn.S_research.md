# Research: sources/gcc/libgcc/config/xtensa/crtn.S

## Purpose
This file closes the Xtensa `.init` and `.fini` sections by providing the matching return sequence for the frame established in `crti.S`.

## Important APIs/Data Structures
It contributes the final code in the `.init` and `.fini` sections rather than standalone helper names. The implicit data structure is again the ABI-specific frame shape: either a windowed frame returned with `retw` or a CALL0 frame holding saved `a0`.

## Control Flow
For the windowed ABI, both sections end with `retw`. For CALL0, each section reloads `a0` from the stack, adds 32 back to `sp`, and uses `ret`.

## Dependencies
The file depends on `xtensa-config-builtin.h`, the same ABI macros used by `crti.S`, and the linker's section-fragment concatenation rules. It also emits `.note.GNU-stack` for Linux/ELF targets.

## Integration Points
This is the terminating half of the Xtensa crt init/fini pair. It must be linked after all intermediate `.init` and `.fini` content so the whole section has a valid epilogue.

## Risks
Any discrepancy from the prologue in `crti.S` would corrupt returns from constructors/destructors globally. Because the file is pure epilogue code, link order is especially important.

## Test/Build Signals
The strongest signal is the exact symmetry with `crti.S`. Validation comes from successful constructor/destructor execution and correct ELF metadata for non-executable stacks on Linux.

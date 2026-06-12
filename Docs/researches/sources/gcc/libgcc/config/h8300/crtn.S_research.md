# Research: sources/gcc/libgcc/config/h8300/crtn.S

## Purpose
Terminates the H8/300 `.init` and `.fini` section functions used by startup and teardown code. These crt fragments rely on link order so all section contributions compose into one callable function.

## Important APIs/Data Structures
- Architecture-selection directives choose the active H8 variant.
- The file contributes either the opening labels or closing `rts` instructions for `.init` and `.fini`.

## Control Flow
The assembler first selects the CPU mode and then emits the relevant section fragment: `crti.S` defines the section entry labels while `crtn.S` closes the composite functions with `rts`.

## Dependencies
Depends on H8 assembler directives and GCC's startup/endfile ordering rules.

## Integration Points
These sources are linked around any other object that contributes constructor or destructor section code.

## Risks
Link-order sensitivity is the central risk; a misplaced crt fragment can produce malformed init/fini functions.

## Test/Build Signals
Build signal is successful assembly in each H8 multilib. Runtime signal is correct constructor/finalizer execution and return behavior.

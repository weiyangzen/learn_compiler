# Research: sources/gcc/libgcc/config/c6x/sfp-machine.h

## Purpose
This header specializes GCC's soft-fp runtime for the target represented by `sources/gcc/libgcc/config/c6x/sfp-machine.h`. It defines word sizes, NaN policy, endian handling, and helper renames or aliases so generic soft-fp code can emit target-correct comparison, arithmetic, and conversion entry points.

## Important APIs/Data Structures
Notable macros/constants: _FP_W_TYPE_SIZE, _FP_W_TYPE, _FP_WS_TYPE, _FP_I_TYPE, _FP_MUL_MEAT_S(R,X,Y), _FP_MUL_MEAT_D(R,X,Y), _FP_MUL_MEAT_Q(R,X,Y), _FP_DIV_MEAT_S(R,X,Y), _FP_DIV_MEAT_D(R,X,Y), _FP_DIV_MEAT_Q(R,X,Y).

## Control Flow
This file is configuration-driven rather than execution-driven. Its control flow shows up indirectly when other libgcc sources include the header and expand the selected macros, aliases, or inline helpers.

## Dependencies
The file is largely self-contained and depends mainly on the target assembler/compiler, the libgcc build macros that select it, and the target ABI itself.

## Integration Points
This file is included by other target libgcc sources rather than linked as an object on its own. Its integration point is the build configuration: when the corresponding target sources are compiled, the macros or inline helpers here change symbol names, data layout, arithmetic policy, or code-generation conventions.

## Risks
Floating-point corner cases matter here; NaN selection, exception behavior, endian assumptions, and tininess policy must match the target ABI exactly.

## Test/Build Signals
Primary validation signal is soft-fp/libgcc floating-point test coverage, especially compare, NaN, endian, and conversion edge cases.

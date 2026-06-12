# Research: sources/gcc/libgcc/config/ft32/lib1funcs.S

## Purpose
This large assembly file provides FT32 software floating-point and integer arithmetic helpers, including single-precision arithmetic/conversion and integer divide/modulo routines.

## Important APIs/Data Structures
- Exports helpers such as `__subsf3`, `__addsf3`, `__mulsf3`, `__divsf3`, `__negsf`, `__fixsfsi`, `__fixunssfsi`, `__floatsisf`, `__floatunsisf`, `__udivsi3`, `__umodsi3`, `__divsi3`, and `__modsi3`.
- Defines shared constants for IEEE-754 single layout and helper tables such as `ntz_table`.
- Uses many local macros to emulate missing FT32 instructions and perform bit manipulations.

## Control Flow
- Floating helpers unpack signs/exponents/mantissas, handle NaN/infinity/denormal corner cases, perform the core arithmetic, and repack results.
- Integer divide/modulo helpers implement classic restoring division logic.
- Conversion helpers translate between integer and single-precision representations using explicit normalization and rounding steps.

## Dependencies
- Depends on FT32 assembler semantics and the machine's lack of direct IEEE-754 hardware support.

## Integration Points
- This is the core FT32 arithmetic runtime used by compiler-emitted libgcc helper calls.
- Works with `ft32/sfp-machine.h` for soft-fp configuration elsewhere in the target.

## Risks
- Because the file mixes many helper families and manual IEEE-754 handling, corner-case coverage is critical.
- Macro-defined pseudo-instructions make the code concise but harder to audit.

## Test/Build Signals
- The strongest signals are floating arithmetic/conversion regressions, integer divide/modulo tests, and linker checks for all exported helper names.

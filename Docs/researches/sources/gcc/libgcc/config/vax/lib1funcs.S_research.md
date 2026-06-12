# Research: sources/gcc/libgcc/config/vax/lib1funcs.S

## Purpose
This file provides VAX implementations of unsigned 32-bit division and modulo for libgcc. It exists to cover cases where the compiler needs helper calls for `__udivsi3` or `__umodsi3`.

## Important APIs/Data Structures
The public routines are `__udivsi3` and `__umodsi3`, emitted only when `L_udivsi3` or `L_umodsi3` is defined. There are no complex data structures; the routines operate directly on VAX argument slots via `%ap` and scratch registers `%r0`-`%r3`.

## Control Flow
Both routines begin by loading the divisor and checking whether its sign bit is set. If neither divisor nor dividend has bit 31 set, the code uses the normal VAX division path (`divl3`) and either returns the quotient directly or reconstructs the remainder.

If the divisor has bit 31 set, the quotient can only be `0` or `1`, so `__udivsi3` uses a compare-plus-carry sequence and `__umodsi3` subtracts the divisor at most once. If only the dividend has bit 31 set, both routines use `ediv` to perform an extended-precision divide that handles the high bit correctly.

## Dependencies
The implementation depends entirely on VAX assembler semantics and instructions such as `divl3`, `ediv`, `adwc`, and `sbwc`. There are no C-level headers or runtime dependencies.

## Integration Points
These symbols plug into the normal libgcc helper mechanism for integer arithmetic. GCC or linked code can call them whenever unsigned division or modulo cannot be expanded inline for the configured VAX target.

## Risks
The behavior relies on VAX-specific signed/unsigned instruction properties and on the ABI's argument layout at `%ap`. Any backend change that altered calling conventions or assumptions about high-bit handling would invalidate this code quickly.

## Test/Build Signals
The file is tiny and strongly self-checking in structure: each helper is emitted only under its matching `L_*` macro, and each ends with a matching `.size`. The main build signal is successful assembly for VAX targets plus runtime arithmetic correctness in libgcc regression coverage.

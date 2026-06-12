# Research: sources/gcc/libgcc/config/frv/lib1funcs.S

## Purpose
This assembly file provides FR-V ABI helper entry points for comparisons, 64-bit logical/arithmetic operations, and move operations that external code may call even if GCC itself no longer emits them directly.

## Important APIs/Data Structures
- Exports helpers such as `__cmpll`, `__cmpf`, `__cmpd`, `__addll`, `__subll`, `__andll`, `__orll`, `__xorll`, `__notll`, and `__cmov`.
- Uses the assembler support macros from `<frv-asm.h>`.
- Some helpers return results via condition code registers (`icc0`) rather than a plain integer register.

## Control Flow
- Integer 64-bit helpers are thin instruction sequences operating on register pairs.
- `__cmpf` and `__cmpd` either use hardware floating compare instructions or spill/call generic soft-fp comparison helpers when hard float is unavailable.
- `__cmov` acts as an ABI-visible move helper corresponding to the C move routines in the same directory.

## Dependencies
- Includes `<frv-asm.h>`.
- Depends on whether `__FRV_HARD_FLOAT__` is defined.

## Integration Points
- Implements external ABI spellings coordinated by `frv-abi.h`.
- Connects assembly-visible entry points with C helpers such as `__cmpsf2`, `__cmpdf2`, and the move routines.

## Risks
- Condition-code-returning helpers are easy to misuse if callers assume ordinary integer return conventions.
- Dual hard-float/soft-float paths increase maintenance surface.

## Test/Build Signals
- Relevant tests include ABI-level calls, hard-vs-soft-float compare coverage, and overlap-safe move semantics.

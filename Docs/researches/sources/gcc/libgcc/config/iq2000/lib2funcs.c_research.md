# Research: sources/gcc/libgcc/config/iq2000/lib2funcs.c

## Purpose
Implements the IQ2000 fallback software multiply helper `__mulsi3` for targets that need a libgcc-provided 32-bit integer multiply routine.

## Important APIs/Data Structures
Defines `USItype` in SI mode and exports `__mulsi3(USItype a, USItype b)`.

## Control Flow
The function performs classic shift-and-add multiplication. It initializes an accumulator to zero, repeatedly tests the low bit of `a`, adds `b` into the accumulator when that bit is set, then shifts `a` right and `b` left until the multiplier becomes zero.

## Dependencies
Depends only on basic C integer semantics and the ABI name `__mulsi3` expected by GCC-generated code on IQ2000.

## Integration Points
Integrated into libgcc as a software arithmetic helper when the backend cannot or does not want to emit a native multiply sequence.

## Risks
The algorithm is simple but assumes unsigned wraparound behavior through the chosen typedef and can be slower than hardware multiply on hot paths.

## Test/Build Signals
Build signals are minimal: this is plain C with a single exported helper. Runtime validation comes from compiler-emitted multiply calls producing the expected low-word result.

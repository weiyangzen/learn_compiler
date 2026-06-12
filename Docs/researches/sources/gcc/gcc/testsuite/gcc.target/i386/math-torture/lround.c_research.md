# Research: sources/gcc/gcc/testsuite/gcc.target/i386/math-torture/lround.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/math-torture/lround.c` is a math runtime torture case for lround. It runs representative rounding or conversion behavior to catch backend/libm mismatches.

## Important APIs/Data Structures
- Defined functions: `testlf, testl, testll, testllf, testll_, testlll`.
- GCC builtins used directly: `__builtin_lroundf, __builtin_lround, __builtin_lroundl, __builtin_llroundf, __builtin_llround, __builtin_llroundl`.

## Control Flow
The file is organized as isolated helper routines (`testlf, testl, testll, testllf, testll_, testlll`). Each routine encodes one operand shape or backend corner case, and 0 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
The file depends mainly on the i386/x86_64 backend, the DejaGnu harness, and the target feature set selected by command-line options or board configuration.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages.

## Risks
Behavioral checks can fail after legitimate ABI or runtime-environment changes if saved-register policy, host feature detection, or floating-point mode handling shifts.

## Test/Build Signals
- `dg-do`: `assemble`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.

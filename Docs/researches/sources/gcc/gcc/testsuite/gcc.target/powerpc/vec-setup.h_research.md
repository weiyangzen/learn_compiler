# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-setup.h

## Purpose
This header is a compact runtime harness for two-element VSX vectors. It exercises constructor syntax, `vec_insert`, direct subscripting, extraction/recombination, and explicit `__builtin_vsx_concat_*` helpers while abstracting over element type and endianness through macros.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_insert`, `vec_extract`, `__builtin_vsx_concat_2df`, `__builtin_vsx_concat_2di`.
- Top-level entry points: `__attribute__`, `main`.
- Macro/configuration surface: `DEBUG0=(STR)		fputs (STR, stdout)`, `DEBUG2=(STR,A,B)		printf (STR, A, B)`, `DEBUG0=(STR)`, `DEBUG2=(STR,A,B)`, `TYPE=double`, `STYPE="double"`, `ZERO=0.0`, `ONE=1.0`.
- Global/static data used by the test: `static int errors = 0;`; `static volatile TYPE		five	= FIVE;`; `static volatile TYPE		six	= SIX;`.
- The harness also relies on endianness macros such as `INIT_ORDER`, `ELEMENT_ORDER`, and `ENDIAN` to keep semantic expectations stable across big-endian and little-endian configurations.

## Control Flow
The header declares small helpers such as `combine`, `combine_insert`, `concat_extract_*`, and array-subscript mutators. Its `main` creates two-element vectors, checks static and global initialization, exercises insertion and extraction combinations, iterates through variable extraction pairs, and finally probes explicit `__builtin_vsx_concat_*` support where applicable.

## Dependencies
- Headers included directly by this file: `altivec.h`, `stdio.h`, `stdlib.h`.
- The file depends on a sibling helper header to contribute most of the function bodies seen by GCC during compilation.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
Because shared headers hide most of the behavior, a local change can silently affect many sibling tests at once.

## Test/Build Signals
- No DejaGNU directives were parsed from the file.

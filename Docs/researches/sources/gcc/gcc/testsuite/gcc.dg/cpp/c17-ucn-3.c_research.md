# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c17-ucn-3.c

## Purpose
This test verifies the absence of pedantic diagnostics for the same disallowed UCN spellings when compiling as plain C17 without `-pedantic`. It is effectively the control case for the stricter `c17-ucn-1.c` and `c17-ucn-2.c` variants.

## Important APIs/Data Structures
The file uses `dg-do compile` and `dg-options "-std=c17"` to define the mode. It reuses the same token probes as the stricter tests: `#if U'\u....'` expressions and `U"..."` string literals bound to dummy pointers. No data structures or helper macros are defined because the point is to exercise the lexical and preprocessing subsystems directly.

## Control Flow
The source proceeds linearly through code points `0x0000` to `0x0023`, emitting a `#if` and a declaration for each `\u` and `\U` spelling. There are no `dg-warning` or `dg-error` annotations because success is defined by quiet acceptance. No runtime code exists.

## Dependencies
Dependencies are limited to the GCC C17 front end, the preprocessor, and the DejaGnu compile harness. The file is self-contained and includes no headers.

## Integration Points
This test is important as a policy regression guard. It complements the pedantic variants by proving that GCC's default C17 mode does not emit warnings for these cases unless an explicit conformance or compatibility warning path is enabled.

## Risks
Because the file expects silence, any new default diagnostic related to UCN validity would break it. The large repeated literal matrix also means accidental truncation or inconsistent coverage can weaken the control comparison against the other UCN files.

## Test/Build Signals
The expected signal is a clean compile under `-std=c17` with no annotated diagnostics. Any warning or error would indicate that GCC changed its default handling of these UCNs.

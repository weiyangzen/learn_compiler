# Research: sources/gcc/gcc/testsuite/gcc.dg/guality/inline-params-2.c

## Purpose
Debug-information quality regression for GCC, with `inline-params-2.c` checking that optimized code still exposes expected variables or expressions through the guality harness.

## Important APIs/Data Structures
- Key entry points/functions: `__attribute__`, `main`.
- Notable macros/constants: `GUALITY_DONT_FORCE_LIVE_AFTER`, `STATIC_INLINE`.

## Control Flow
The file is organized around `__attribute__`, `main`. It uses 1 loop construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- Included headers/modules: `guality.h`.
- Listed in-subset local dependencies: `sources/gcc/gcc/testsuite/gcc.dg/guality/guality.h`.
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do run `, `dg-options "-g" `.
- Integration point is the guality runtime/GDB protocol, where macros create debugger observation points and the testsuite compares optimized debug info against live execution state.

## Risks
- Debug-quality tests are timing- and tooling-sensitive because they rely on debugger visibility, optimization barriers, and variable liveness at precise source locations.

## Test/Build Signals
- Harness directives found: `dg-do run `, `dg-options "-g" `.
- Size signal: 37 source line(s), 2 named function definition(s), 1 loop(s), 0 conditional(s).

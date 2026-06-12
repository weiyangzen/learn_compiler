# Research: sources/gcc/gcc/testsuite/gcc.dg/guality/inline-params.c

## Purpose
Debug-information quality regression for GCC, with `inline-params.c` checking that optimized code still exposes expected variables or expressions through the guality harness.

## Important APIs/Data Structures
- Key entry points/functions: `__attribute__`, `main`.
- Important data shapes: `a`, `b`, `c`.
- Notable macros/constants: `GUALITY_DONT_FORCE_LIVE_AFTER`, `STATIC_INLINE`.

## Control Flow
The file is organized around `__attribute__`, `main`. It uses 1 conditional construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- Included headers/modules: `guality.h`.
- Listed in-subset local dependencies: `sources/gcc/gcc/testsuite/gcc.dg/guality/guality.h`.
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do run `, `dg-options "-g -fno-early-inlining -fno-ipa-sra" `, `dg-xfail-run-if "" { ! aarch64*-*-* `.
- Integration point is the guality runtime/GDB protocol, where macros create debugger observation points and the testsuite compares optimized debug info against live execution state.

## Risks
- Portability risk is explicit: target gating, skip/xfail rules, or effective-target requirements mean the test only makes sense under certain architectures or runtime capabilities.
- Debug-quality tests are timing- and tooling-sensitive because they rely on debugger visibility, optimization barriers, and variable liveness at precise source locations.

## Test/Build Signals
- Harness directives found: `dg-do run `, `dg-options "-g -fno-early-inlining -fno-ipa-sra" `, `dg-xfail-run-if "" { ! aarch64*-*-* `.
- Size signal: 45 source line(s), 2 named function definition(s), 0 loop(s), 1 conditional(s).

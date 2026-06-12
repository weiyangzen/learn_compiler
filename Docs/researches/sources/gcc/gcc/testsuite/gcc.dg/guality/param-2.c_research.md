# Research: sources/gcc/gcc/testsuite/gcc.dg/guality/param-2.c

## Purpose
Debug-information quality regression for GCC, with `param-2.c` checking that optimized code still exposes expected variables or expressions through the guality harness.

## Important APIs/Data Structures
- Key entry points/functions: `__attribute__`, `main`.
- Important data shapes: `uintptr_t`, `pa`.

## Control Flow
The file is organized around `__attribute__`, `main`. It uses 2 conditional construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do run `, `dg-options "-g -fno-var-tracking-assignments" `, `dg-skip-if "" { *-*-* `, `dg-final { gdb-test 20 "str.pa" "31415927" `, `dg-final { gdb-test 20 "str.pb" "27182818" `.
- Integration point is the guality runtime/GDB protocol, where macros create debugger observation points and the testsuite compares optimized debug info against live execution state.

## Risks
- Portability risk is explicit: target gating, skip/xfail rules, or effective-target requirements mean the test only makes sense under certain architectures or runtime capabilities.
- Debug-quality tests are timing- and tooling-sensitive because they rely on debugger visibility, optimization barriers, and variable liveness at precise source locations.

## Test/Build Signals
- Harness directives found: `dg-do run `, `dg-options "-g -fno-var-tracking-assignments" `, `dg-skip-if "" { *-*-* `, `dg-final { gdb-test 20 "str.pa" "31415927" `, `dg-final { gdb-test 20 "str.pb" "27182818" `.
- Size signal: 33 source line(s), 2 named function definition(s), 0 loop(s), 2 conditional(s).

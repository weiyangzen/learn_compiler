# Research: sources/gcc/gcc/testsuite/gcc.dg/guality/zero-length-array.c

## Purpose
Debug-information quality regression for GCC, with `zero-length-array.c` checking that optimized code still exposes expected variables or expressions through the guality harness.

## Important APIs/Data Structures
- Key entry points/functions: `main`.

## Control Flow
The file is organized around `main`. It uses 1 conditional construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do run `, `dg-options "-std=c17 -g" `, `dg-final { gdb-test . "type:zla" "struct { int foo; int bar[0]; `, `dg-final { gdb-test . "type:fam" "struct { int foo; int bar[]; `.
- Integration point is the guality runtime/GDB protocol, where macros create debugger observation points and the testsuite compares optimized debug info against live execution state.

## Risks
- Debug-quality tests are timing- and tooling-sensitive because they rely on debugger visibility, optimization barriers, and variable liveness at precise source locations.

## Test/Build Signals
- Harness directives found: `dg-do run `, `dg-options "-std=c17 -g" `, `dg-final { gdb-test . "type:zla" "struct { int foo; int bar[0]; `, `dg-final { gdb-test . "type:fam" "struct { int foo; int bar[]; `.
- Size signal: 23 source line(s), 1 named function definition(s), 0 loop(s), 1 conditional(s).

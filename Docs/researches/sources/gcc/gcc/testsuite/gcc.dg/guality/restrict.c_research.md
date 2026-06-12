# Research: sources/gcc/gcc/testsuite/gcc.dg/guality/restrict.c

## Purpose
Debug-information quality regression for GCC, with `restrict.c` checking that optimized code still exposes expected variables or expressions through the guality harness.

## Important APIs/Data Structures
- Key entry points/functions: `__attribute__`, `main`.

## Control Flow
The file is organized around `__attribute__`, `main`. It uses 2 loop construct(s), 1 conditional construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do run `, `dg-options "-std=c99 -gdwarf-3" `, `dg-final { gdb-test 30 "type:ip" "int *" `, `dg-final { gdb-test 30 "type:cip" "const int *" `, `dg-final { gdb-test 30 "type:irp" "int * restrict" `, `dg-final { gdb-test 30 "type:icp" "int * const" `, and 7 more.
- Integration point is the guality runtime/GDB protocol, where macros create debugger observation points and the testsuite compares optimized debug info against live execution state.

## Risks
- Debug-quality tests are timing- and tooling-sensitive because they rely on debugger visibility, optimization barriers, and variable liveness at precise source locations.

## Test/Build Signals
- Harness directives found: `dg-do run `, `dg-options "-std=c99 -gdwarf-3" `, `dg-final { gdb-test 30 "type:ip" "int *" `, `dg-final { gdb-test 30 "type:cip" "const int *" `, `dg-final { gdb-test 30 "type:irp" "int * restrict" `, `dg-final { gdb-test 30 "type:icp" "int * const" `, `dg-final { gdb-test 30 "type:cirp" "const int * restrict" `, `dg-final { gdb-test 30 "type:icrp" "int * const restrict" `, `dg-final { gdb-test 30 "type:cicrp" "const int * const restrict" `, `dg-final { gdb-test 30 "type:cvirp" "int * const volatile restrict" `, and 3 more.
- Size signal: 48 source line(s), 2 named function definition(s), 2 loop(s), 1 conditional(s).

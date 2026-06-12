# Research: sources/gcc/gcc/testsuite/gcc.dg/guality/asm-1.c

## Purpose
Debug-information quality regression for GCC, with `asm-1.c` checking that optimized code still exposes expected variables or expressions through the guality harness.

## Important APIs/Data Structures
- Key entry points/functions: `__attribute__`, `main`.
- Important data shapes: `A`.
- Compiler builtins under test: `__builtin_memset`.

## Control Flow
The file is organized around `__attribute__`, `main`. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- Included headers/modules: `../nop.h`.
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do run `, `dg-options "-g" `, `dg-final { gdb-test .+1 "f" "14" `.
- Integration point is the guality runtime/GDB protocol, where macros create debugger observation points and the testsuite compares optimized debug info against live execution state.

## Risks
- Debug-quality tests are timing- and tooling-sensitive because they rely on debugger visibility, optimization barriers, and variable liveness at precise source locations.

## Test/Build Signals
- Harness directives found: `dg-do run `, `dg-options "-g" `, `dg-final { gdb-test .+1 "f" "14" `.
- Size signal: 27 source line(s), 2 named function definition(s), 0 loop(s), 0 conditional(s).
- Builtin signal: `__builtin_memset` appears directly in the source, so the test reaches specific frontend or expansion hooks.

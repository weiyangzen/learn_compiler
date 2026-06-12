# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/pr-crossing-jump-1.c

## Purpose
Regression test for GCC RISC-V bug pr-crossing-jump-1 that preserves a reduced reproducer and checks the backend or front end behavior expected after the fix.

## Important APIs/Data Structures
Key symbols: handle_error, __builtin_expect.
Builtins under test: __builtin_expect.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks; the code uses explicit abort paths to signal semantic regressions; primary entry points in this file are handle_error.

## Dependencies
- DejaGnu directives: dg-do compile; dg-require-effective-target freorder; dg-options "-O2 -freorder-blocks-and-partition".
- externally provided functions/types referenced from this TU: abort.

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.

## Risks
- the reduced reproducer is intentionally narrow, so unrelated backend heuristic shifts can still affect the expected code shape.

## Test/Build Signals
- mode/options: dg-do compile | dg-require-effective-target freorder | dg-options "-O2 -freorder-blocks-and-partition"
- validation directives: { dg-final { scan-assembler "jump\\t\\.L\[0-9\]+,ra" } }

# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/pr-crossing-jump-2.c

## Purpose
Regression test for GCC RISC-V bug pr-crossing-jump-2 that preserves a reduced reproducer and checks the backend or front end behavior expected after the fix.

## Important APIs/Data Structures
Key symbols: cold_path_1, cold_path_2, validate, __builtin_expect.
Builtins under test: __builtin_expect.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks; the code uses explicit abort paths to signal semantic regressions; primary entry points in this file are cold_path_1, cold_path_2, validate.

## Dependencies
- DejaGnu directives: dg-do compile; dg-require-effective-target freorder; dg-options "-O2 -freorder-blocks-and-partition".
- externally provided functions/types referenced from this TU: abort.

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.

## Test/Build Signals
- mode/options: dg-do compile | dg-require-effective-target freorder | dg-options "-O2 -freorder-blocks-and-partition"
- validation directives: { dg-final { scan-assembler-times "jump\\t\\.L\[0-9\]+,ra" 2 } }

# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/overflow-2.c

## Purpose
SPARC target regression test. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `my_uadd_overflow`, `my_usub_overflow`, `my_uneg_overflow`, `my_add_overflow`, `my_sub_overflow`, `my_neg_overflow`.
- Builtins/APIs under test: `__builtin_add_overflow`, `__builtin_sub_overflow`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.
- External includes referenced here: `stdbool.h`, `stdint.h`.

## Control Flow
- Control enters through `my_uadd_overflow`, `my_usub_overflow`, `my_uneg_overflow`, `my_add_overflow` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-O -fno-pie -mcpu=v8"`.
- Effective-target gating: `dg-require-effective-target ilp32`.
- Source-level dependencies: `stdbool.h`, `stdint.h`.

## Integration Points
- The main integration point is the SPARC backend lowering for `__builtin_add_overflow`, `__builtin_sub_overflow`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- DejaGnu post-processing checks `scan-assembler-not`, `scan-assembler-times` against patterns such as `addcc %`, `addxcc %`, `subcc %`, `subxcc %`, `addx %`, `blu`, and 3 more.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-O -fno-pie -mcpu=v8"`; `dg-require-effective-target ilp32`.
- Final validation signals: `scan-assembler-times` on `addcc %`; `scan-assembler-times` on `addxcc %`; `scan-assembler-times` on `subcc %`; `scan-assembler-times` on `subxcc %`; `scan-assembler-times` on `addx %`; `scan-assembler-times` on `blu`; `scan-assembler-times` on `bvs`; `scan-assembler-not` on `cmp %`; `scan-assembler-not` on `save %`.

# Research: sources/gcc/gcc/testsuite/gcc.target/sh/strlen.c

## Purpose
Check that the __builtin_strlen function is inlined with cmp/str when optimizing for speed. Check that no test for alignment is needed. The file drives target builtins and checks that GCC emits the intended instructions or optimized constants. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `test00`, `test03`.
- Builtins/APIs under test: `__builtin_assume_aligned`, `__builtin_strlen`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.

## Control Flow
- Control enters through `test00`, `test03` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-O2"`.

## Integration Points
- The main integration point is the SuperH (SH) backend lowering for `__builtin_assume_aligned`, `__builtin_strlen`, with pass/fail determined by emitted instructions, helper calls, or optimized dumps.
- DejaGnu post-processing checks `scan-assembler-not`, `scan-assembler-times` against patterns such as `jmp`, `cmp/str`, `tst #3`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.
- The test assumes a specific builtin-to-lowering contract; valid backend improvements that choose a different equivalent sequence may require expectation updates.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-O2"`.
- Final validation signals: `scan-assembler-not` on `jmp`; `scan-assembler-times` on `cmp/str`; `scan-assembler-times` on `tst #3`.

# Research: sources/gcc/gcc/testsuite/gcc.target/sh/pr50749-qihisi-postinc-4.c

## Purpose
PR target/50749: Verify that post-increment addressing is generated inside a loop. The file is primarily a code-generation regression check keyed off final scan directives. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `test_func_00`, `test_func_01`, `test_func_02`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.

## Control Flow
- Control enters through `test_func_00`, `test_func_01`, `test_func_02` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Observable control-flow signals: `while` loops.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-O2"`.

## Integration Points
- The main integration point is the SuperH (SH) backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- DejaGnu post-processing checks `scan-assembler-times` against patterns such as `mov.b @r[0-9]+\+,r[0-9]+`, `mov.w @r[0-9]+\+,r[0-9]+`, `mov.l @r[0-9]+\+,r[0-9]+`.

## Risks
- Some final scans are marked with `xfail`, which documents known backend gaps or unstable pattern matching for this case.
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-O2"`.
- Final validation signals: `scan-assembler-times` on `mov.b @r[0-9]+\+,r[0-9]+` with `xfail`; `scan-assembler-times` on `mov.w @r[0-9]+\+,r[0-9]+` with `xfail`; `scan-assembler-times` on `mov.l @r[0-9]+\+,r[0-9]+` with `xfail`.

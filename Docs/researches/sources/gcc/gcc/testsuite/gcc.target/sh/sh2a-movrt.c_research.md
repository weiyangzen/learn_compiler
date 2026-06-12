# Research: sources/gcc/gcc/testsuite/gcc.target/sh/sh2a-movrt.c

## Purpose
Testcase to check generation of a SH2A specific instruction for 'MOVRT Rn'. The file is primarily a code-generation regression check keyed off final scan directives. DejaGnu runs it as `compile { target { sh2a } }`.

## Important APIs/Data Structures
- Defined functions: `foo`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.

## Control Flow
- Control enters through `foo` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Observable control-flow signals: `if` branches.

## Dependencies
- Primary DejaGnu action: `compile { target { sh2a } }`.
- Target/build options in this file: `dg-options "-O1"`.

## Integration Points
- The main integration point is the SuperH (SH) backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `movrt`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.

## Test/Build Signals
- Directive signals: `dg-do compile { target { sh2a } }`; `dg-options "-O1"`.
- Final validation signals: `scan-assembler` on `movrt`.

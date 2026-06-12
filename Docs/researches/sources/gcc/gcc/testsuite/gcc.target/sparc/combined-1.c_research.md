# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/combined-1.c

## Purpose
This should be transformed into ~b & a. The file is primarily a code-generation regression check keyed off final scan directives. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `fun16`, `fun32`, `fun16b`, `fun32b`.
- Important data structures: GNU vector types via `vector_size` attributes.
- Attributes/signatures that matter for lowering: `vector_size(8`.

## Control Flow
- Control enters through `fun16`, `fun32`, `fun16b`, `fun32b` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-O -mcpu=ultrasparc -mvis"`.

## Integration Points
- The main integration point is the SPARC backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- DejaGnu post-processing checks `scan-assembler-times` against patterns such as `fandnot1 %`, `for %`, `fpadd`, `fxor %`, `fpsub`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-O -mcpu=ultrasparc -mvis"`.
- Final validation signals: `scan-assembler-times` on `fandnot1 %`; `scan-assembler-times` on `for %`; `scan-assembler-times` on `fpadd`; `scan-assembler-times` on `fxor %`; `scan-assembler-times` on `fpsub`.

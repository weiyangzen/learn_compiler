# Research: sources/gcc/gcc/testsuite/gcc.target/sh/sh4a-fsrra.c

## Purpose
Verify that we generate single-precision square root reciprocal approximate (fsrra) in fast math mode on SH4A with FPU. The file is primarily a code-generation regression check keyed off final scan directives. DejaGnu runs it as `compile { target { has_fsrra } }`.

## Important APIs/Data Structures
- Defined functions: `approximate`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.
- External includes referenced here: `math.h`.

## Control Flow
- Control enters through `approximate` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile { target { has_fsrra } }`.
- Target/build options in this file: `dg-options "-O -ffast-math"`.
- Source-level dependencies: `math.h`.

## Integration Points
- The main integration point is the SuperH (SH) backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `fsrra`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.

## Test/Build Signals
- Directive signals: `dg-do compile { target { has_fsrra } }`; `dg-options "-O -ffast-math"`.
- Final validation signals: `scan-assembler` on `fsrra`.

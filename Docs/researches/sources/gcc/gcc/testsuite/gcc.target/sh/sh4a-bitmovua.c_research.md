# Research: sources/gcc/gcc/testsuite/gcc.target/sh/sh4a-bitmovua.c

## Purpose
Verify that we generate movua to load unaligned 32-bit values on SH4A. Aligned. The file is primarily a code-generation regression check keyed off final scan directives. DejaGnu runs it as `run { target { sh4a } }`.

## Important APIs/Data Structures
- Defined functions: `f0`, `f1`, `f2`, `f3`, `f4`, `g0`, `g1`, `g2`, `g3`, `g4`, and 1 more.
- Important data structures: structs `s0`, `s1`, `s2`, `s3`, `s4`, `u0`, `u1`, `u2`, `u3`, `u4`.
- External includes referenced here: `assert.h`.

## Control Flow
- Control enters through `f0`, `f1`, `f2`, `f3` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Observable control-flow signals: a `main` harness.

## Dependencies
- Primary DejaGnu action: `run { target { sh4a } }`.
- Target/build options in this file: `dg-options "-O1 -save-temps -fno-inline"`.
- Source-level dependencies: `assert.h`.

## Integration Points
- The main integration point is the SuperH (SH) backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- DejaGnu post-processing checks `scan-assembler-times` against patterns such as `movua.l`.
- Runtime-oriented files also integrate with the target ABI and C runtime because success depends on actual execution, preserved values, or hardware state.

## Risks
- Run coverage is semantically stronger, but it is sensitive to target availability, OS support, and hardware feature gating.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.

## Test/Build Signals
- Directive signals: `dg-do run { target { sh4a } }`; `dg-options "-O1 -save-temps -fno-inline"`.
- Final validation signals: `scan-assembler-times` on `movua.l`.

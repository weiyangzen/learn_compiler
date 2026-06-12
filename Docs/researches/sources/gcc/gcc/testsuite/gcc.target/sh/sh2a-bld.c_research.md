# Research: sources/gcc/gcc/testsuite/gcc.target/sh/sh2a-bld.c

## Purpose
A testcase to check generation of the following SH2A specific instructions. BLD #imm3, Rn BLD.B #imm3, @(disp12, Rn) The file is primarily a code-generation regression check keyed off final scan directives. DejaGnu runs it as `compile { target { sh2a } }`.

## Important APIs/Data Structures
- Defined functions: `main`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.

## Control Flow
- Control enters through `main` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Observable control-flow signals: a `main` harness.

## Dependencies
- Primary DejaGnu action: `compile { target { sh2a } }`.
- Target/build options in this file: `dg-options "-Os -mbitops"`.

## Integration Points
- The main integration point is the SuperH (SH) backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `bld`, `bld.b`.
- Runtime-oriented files also integrate with the target ABI and C runtime because success depends on actual execution, preserved values, or hardware state.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.

## Test/Build Signals
- Directive signals: `dg-do compile { target { sh2a } }`; `dg-options "-Os -mbitops"`.
- Final validation signals: `scan-assembler` on `bld`; `scan-assembler` on `bld.b`.

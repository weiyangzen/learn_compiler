# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/cbcond-2.c

## Purpose
SPARC target regression test. The file is primarily a code-generation regression check keyed off final scan directives. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `cbcondne`, `cbconde`, `cbcondl`, `cbcondle`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.

## Control Flow
- Control enters through `cbcondne`, `cbconde`, `cbcondl`, `cbcondle` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Observable control-flow signals: `if` branches.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-O -mcbcond"`.
- Effective-target gating: `dg-require-effective-target lp64`.

## Integration Points
- The main integration point is the SPARC backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `cxbe %`, `cxbne %`, `cxbl|cxbge %`, `cxble|cxbg %`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-O -mcbcond"`; `dg-require-effective-target lp64`.
- Final validation signals: `scan-assembler` on `cxbe %`; `scan-assembler` on `cxbne %`; `scan-assembler` on `cxbl|cxbge %`; `scan-assembler` on `cxble|cxbg %`.

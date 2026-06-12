# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/fmaf-1.c

## Purpose
SPARC target regression test. The file is primarily a code-generation regression check keyed off final scan directives. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `fmadds`, `fmsubs`, `fnmadds`, `fnmsubs`, `fmaddd`, `fmsubd`, `fnmaddd`, `fnmsubd`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.

## Control Flow
- Control enters through `fmadds`, `fmsubs`, `fnmadds`, `fnmsubs` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-O2 -mfmaf"`.

## Integration Points
- The main integration point is the SPARC backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `fmadds %`, `fmsubs %`, `fnmadds %`, `fnmsubs %`, `fmaddd %`, `fmsubd %`, and 2 more.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-O2 -mfmaf"`.
- Final validation signals: `scan-assembler` on `fmadds %`; `scan-assembler` on `fmsubs %`; `scan-assembler` on `fnmadds %`; `scan-assembler` on `fnmsubs %`; `scan-assembler` on `fmaddd %`; `scan-assembler` on `fmsubd %`; `scan-assembler` on `fnmaddd %`; `scan-assembler` on `fnmsubd %`.

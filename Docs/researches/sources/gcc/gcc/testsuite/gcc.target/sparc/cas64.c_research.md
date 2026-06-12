# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/cas64.c

## Purpose
PR target/49660 The file is primarily a code-generation regression check keyed off final scan directives. DejaGnu runs it as `compile { target sparc*-*-solaris2.* }`.

## Important APIs/Data Structures
- Defined functions: `cas64`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.
- External includes referenced here: `stdint.h`.

## Control Flow
- Control enters through `cas64` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile { target sparc*-*-solaris2.* }`.
- Source-level dependencies: `stdint.h`.

## Integration Points
- The main integration point is the SPARC backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- DejaGnu post-processing checks `scan-assembler-not` against patterns such as `compare_and_swap_8`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.

## Test/Build Signals
- Directive signals: `dg-do compile { target sparc*-*-solaris2.* }`.
- Final validation signals: `scan-assembler-not` on `compare_and_swap_8`.

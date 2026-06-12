# Research: sources/gcc/gcc/testsuite/gcc.target/sh/torture/pragma-isr.c

## Purpose
Check whether rte is generated for two ISRs. The file is primarily a code-generation regression check keyed off final scan directives. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `isr1`, `isr2`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.
- Pragmas materially shape code generation: `interrupt`, `interrupt`.

## Control Flow
- Control enters through `isr1`, `isr2` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.
- Compiler pragmas are part of the dependency surface because they directly alter backend code generation for this test.

## Integration Points
- The main integration point is the SuperH (SH) backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- DejaGnu post-processing checks `scan-assembler-times` against patterns such as `rte`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.

## Test/Build Signals
- Directive signals: `dg-do compile`.
- Final validation signals: `scan-assembler-times` on `rte`.

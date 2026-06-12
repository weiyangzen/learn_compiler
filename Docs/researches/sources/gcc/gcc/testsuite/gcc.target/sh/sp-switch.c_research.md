# Research: sources/gcc/gcc/testsuite/gcc.target/sh/sp-switch.c

## Purpose
SuperH (SH) target regression test. The file is primarily a code-generation regression check keyed off final scan directives. DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `f`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.
- Attributes/signatures that matter for lowering: `interrupt_handler, sp_switch ("alt_stack"`.

## Control Flow
- Control enters through `f` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile`.

## Integration Points
- The main integration point is the SuperH (SH) backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- DejaGnu post-processing checks `scan-assembler` against patterns such as `mov r0,r15`, `.long [_]*alt_stack`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.

## Test/Build Signals
- Directive signals: `dg-do compile`.
- Final validation signals: `scan-assembler` on `mov r0,r15`; `scan-assembler` on `.long [_]*alt_stack`.

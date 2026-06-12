# Research: sources/gcc/gcc/testsuite/gcc.target/sh/sh2a-tbr-jump.c

## Purpose
Testcase to check generation of a SH2A specific, TBR relative jump instruction - 'JSR @@(disp8,TBR)'. The file is primarily a code-generation regression check keyed off final scan directives. DejaGnu runs it as `compile { target { sh2a } }`.

## Important APIs/Data Structures
- Defined functions: `bar`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.
- Attributes/signatures that matter for lowering: `function_vector(10`, `function_vector(18`.

## Control Flow
- Control enters through `bar` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile { target { sh2a } }`.

## Integration Points
- The main integration point is the SuperH (SH) backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- DejaGnu post-processing checks `scan-assembler-times` against patterns such as `jsr/n\ @@\(40,tbr\)`, `jsr/n\ @@\(72,tbr\)`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.

## Test/Build Signals
- Directive signals: `dg-do compile { target { sh2a } }`.
- Final validation signals: `scan-assembler-times` on `jsr/n\ @@\(40,tbr\)`; `scan-assembler-times` on `jsr/n\ @@\(72,tbr\)`.

# Research: sources/gcc/gcc/testsuite/gcc.target/sh/pragma-isr-trapa2.c

## Purpose
Check that no interrupt-specific register saves are generated. The function call will require to load the address first into a register, then use that for a jsr or jmp.  It will also need to load a constant address in order to load fpscr. Expect that fpscr needs to be saved, loaded and restored. The file is primarily a code-generation regression check keyed off final scan directives. DejaGnu runs it as `compile { target { { any_fpu } && nonpic } }`.

## Important APIs/Data Structures
- Defined functions: `isr`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.
- Pragmas materially shape code generation: `trapa`.

## Control Flow
- Control enters through `isr` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile { target { { any_fpu } && nonpic } }`.
- Target/build options in this file: `dg-options "-O"`.
- Compiler pragmas are part of the dependency surface because they directly alter backend code generation for this test.

## Integration Points
- The main integration point is the SuperH (SH) backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- DejaGnu post-processing checks `scan-assembler-not`, `scan-assembler-times` against patterns such as `rte`, `mov.l r[0-9],@-r15`, `mov.l r1[0-4],@-r15`, `macl`, `[^_]fpscr`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.

## Test/Build Signals
- Directive signals: `dg-do compile { target { { any_fpu } && nonpic } }`; `dg-options "-O"`.
- Final validation signals: `scan-assembler-times` on `rte`; `scan-assembler-not` on `mov.l r[0-9],@-r15`; `scan-assembler-not` on `mov.l r1[0-4],@-r15`; `scan-assembler-not` on `macl`; `scan-assembler-times` on `[^_]fpscr`.

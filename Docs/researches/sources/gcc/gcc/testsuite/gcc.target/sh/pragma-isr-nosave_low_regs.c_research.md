# Research: sources/gcc/gcc/testsuite/gcc.target/sh/pragma-isr-nosave_low_regs.c

## Purpose
A call will clobber all call-saved registers. If #pragma nosave_low_regs is specified, do not save/restore r0..r7. (On SH3* and SH4* r0..r7 are banked) Call-saved registers r8..r14 also don't need to be restored. To test that we look for register push insns such as 'mov.l r0,@-r15'. The file is primarily a code-generation regression check keyed off final scan directives. DejaGnu runs it as `compile { target { { banked_r0r7_isr } && nonpic } }`.

## Important APIs/Data Structures
- Defined functions: `isr`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.
- Pragmas materially shape code generation: `interrupt`, `nosave_low_regs`.

## Control Flow
- Control enters through `isr` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile { target { { banked_r0r7_isr } && nonpic } }`.
- Target/build options in this file: `dg-options "-O"`.
- Compiler pragmas are part of the dependency surface because they directly alter backend code generation for this test.

## Integration Points
- The main integration point is the SuperH (SH) backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- DejaGnu post-processing checks `scan-assembler-not`, `scan-assembler-times` against patterns such as `rte`, `mov.l r[0-9],@-r15`, `mov.l r1[0-4],@-r15`, `macl`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.

## Test/Build Signals
- Directive signals: `dg-do compile { target { { banked_r0r7_isr } && nonpic } }`; `dg-options "-O"`.
- Final validation signals: `scan-assembler-times` on `rte`; `scan-assembler-not` on `mov.l r[0-9],@-r15`; `scan-assembler-not` on `mov.l r1[0-4],@-r15`; `scan-assembler-times` on `macl`.

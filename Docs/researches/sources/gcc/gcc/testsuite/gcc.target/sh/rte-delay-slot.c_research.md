# Research: sources/gcc/gcc/testsuite/gcc.target/sh/rte-delay-slot.c

## Purpose
This test checks if the compiler generates a pop instruction in the delay slot after rte.  For the sh and sh2, the rte instruction reads the return pc from the stack and any pop in the delay slot crashes the hardware. Incorrect code generated mov.l   @r15+,r1 rte mov.l   @r15+,r14 The right code should be mov.l   @r15+,r1 mov.l   @r15+,r14 rte nop The file is primarily a code-generation regression check keyed off final scan directives. DejaGnu runs it as `compile { target { stack_save_isr } }`.

## Important APIs/Data Structures
- Defined functions: `INT_MTU2_1_TGIA1`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.
- Attributes/signatures that matter for lowering: `interrupt_handler`.

## Control Flow
- Control enters through `INT_MTU2_1_TGIA1` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Observable control-flow signals: `for` loops.

## Dependencies
- Primary DejaGnu action: `compile { target { stack_save_isr } }`.
- Target/build options in this file: `dg-options "-O2"`.

## Integration Points
- The main integration point is the SuperH (SH) backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- DejaGnu post-processing checks `scan-assembler-not` against patterns such as ` rte \n mov.l @r15\+`.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.
- Pure assembler regex checks are brittle with respect to mnemonic aliases, scheduling, register allocation, and formatting changes in the backend printer.

## Test/Build Signals
- Directive signals: `dg-do compile { target { stack_save_isr } }`; `dg-options "-O2"`.
- Final validation signals: `scan-assembler-not` on ` rte \n mov.l @r15\+`.

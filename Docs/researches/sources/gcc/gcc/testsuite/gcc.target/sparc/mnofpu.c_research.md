# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/mnofpu.c

## Purpose
PR target/35664 Tetstcase by Mike Stein <mstein.lists@googlemail.com> DejaGnu runs it as `compile`.

## Important APIs/Data Structures
- Defined functions: `__attribute__`, `e1000e_update_stats`.
- Important data structures: typedefs `u16`, `u32`, `u64`, `u8`; structs `e1000_adapter`, `e1000_dev_spec_ich8lan`, `e1000_hw`, `e1000_hw_stats`, `e1000_rx_desc`, `e1000_shadow_ram`, `pt_regs`, `task_struct`.
- Attributes/signatures that matter for lowering: `always_inline`.

## Control Flow
- Control enters through `__attribute__`, `e1000e_update_stats` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Observable control-flow signals: `if` branches.

## Dependencies
- Primary DejaGnu action: `compile`.
- Target/build options in this file: `dg-options "-O2 -mno-fpu"`.

## Integration Points
- The main integration point is the SPARC backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.

## Test/Build Signals
- Directive signals: `dg-do compile`; `dg-options "-O2 -mno-fpu"`.
- There are no `dg-final` scan directives in this file, so the primary signal is whether compile/link/run succeeds under the requested target settings.

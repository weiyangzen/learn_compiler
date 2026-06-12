# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/asm-subreg-1.c

## Purpose
This file is a GCC testsuite case for `asm-subreg-1.c` focused on optimizer and code-generation torture coverage. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. Top-level source comments describe the intent as PR middle-end/20491. It is part of the torture bucket, so the same source is intended to survive a wide optimization matrix rather than a single narrowly scripted pass. The visible callable surface centers on evas_common_convert_yuv_420p_601_rgba.

## Important APIs/data structures
- Functions declared or defined in the file: evas_common_convert_yuv_420p_601_rgba.
- File-scope objects or declaration anchors: _const_32.

## Control flow
Control enters through evas_common_convert_yuv_420p_601_rgba when the testcase needs executable code. Statement-level control flow is intentionally shallow.

## Dependencies
The file depends on surviving many optimization levels and targets without relying on one narrow pass implementation.

## Integration points
`dg-do` contributes compile. `dg-skip-if` appears 1 time(s) to gate targets or verify the final artifact. The source path `sources/gcc/gcc/testsuite/gcc.dg/torture/asm-subreg-1.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Target gating indicates environment or architecture sensitivity. Torture cases risk latent UB assumptions being exposed differently across targets and optimization pipelines.

## Test/build signals
Build/test signal summary: 15 source lines, 388 bytes, 1 `dg-do` marker(s), 1 `dg-skip-if` marker(s), optimizer and code-generation torture coverage.

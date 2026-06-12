# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xtheadbb-li-rotr.c

## Purpose
Exercises instruction selection or feature-macro exposure for a T-Head RISC-V extension. Most files are compact wrappers chosen to produce one distinctive instruction family so the assembler scans can detect backend drift quickly.

## Important APIs/Data Structures
- Test entry points: `li_th_srri_1, li_th_srri_2, li_th_srri_3, li_th_srri_4, li_th_srri_5, li_th_srri_6, li_th_srri_7`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The file uses a bank of compact wrappers to isolate many related lowering cases. The visible code contains 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most functions are single-purpose probes with almost no ambient control flow.

## Dependencies
- Compiler options under test: `-march=rv64gc_xtheadbb -mabi=lp64`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } {"-O0" "-Os" "-Og" "-Oz" "-flto" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { check-function-bodies "**" "" } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gc_xtheadbb -mabi=lp64" } */`
- `/* { dg-skip-if "" { *-*-* } {"-O0" "-Os" "-Og" "-Oz" "-flto" } } */`
- `/* { dg-final { check-function-bodies "**" "" } } */`

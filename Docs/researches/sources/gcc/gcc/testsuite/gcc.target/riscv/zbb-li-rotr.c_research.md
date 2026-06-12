# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zbb-li-rotr.c

## Purpose
Exercises instruction selection for the standard Zbb bit-manip extension. Each file encodes a small arithmetic, rotate, compare, or boolean idiom chosen to collapse into one or a few Zbb mnemonics with stable scan expectations.

## Important APIs/Data Structures
- Test entry points: `li_rori_1, li_rori_2, li_rori_3, li_rori_4, li_rori_5, li_rori_6, li_rori_7`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The file uses a bank of compact wrappers to isolate many related lowering cases. The visible code contains 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most functions are single-purpose probes with almost no ambient control flow.

## Dependencies
- Compiler options under test: `-march=rv64gc_zbb -mabi=lp64`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } {"-O0" "-Os" "-Og" "-Oz" "-flto" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { check-function-bodies "**" "" } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gc_zbb -mabi=lp64" } */`
- `/* { dg-skip-if "" { *-*-* } {"-O0" "-Os" "-Og" "-Oz" "-flto" } } */`
- `/* { dg-final { check-function-bodies "**" "" } } */`

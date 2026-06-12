# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/target-attr-06.c

## Purpose
Validates per-function RISC-V target attributes, especially how `arch=`, `cpu=`, and `tune=` clauses override or merge with translation-unit defaults. The wrappers are intentionally simple so the checks focus on emitted `.option arch` state and instruction-selection differences such as `sh1add` versus shift-plus-add.

## Important APIs/Data Structures
- Test entry points: `foo, bar`.
- Function target attributes under test: `cpu=sifive-u74;tune=sifive-5-series;arch=rv64gc_zba`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc_zba -O2 -mabi=lp64 -mtune=rocket`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } { "-flto" } { "" } } */`.
- Attribute parser dependency: `cpu=sifive-u74;tune=sifive-5-series;arch=rv64gc_zba`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { check-function-bodies "**" "" } } */`. That puts the file on the boundary between attribute parsing, option canonicalization, and final instruction selection.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- These files sit at the interaction of TU-wide flags and per-function overrides, so changes in option precedence can alter both assembly and diagnostics.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-skip-if "" { *-*-* } { "-flto" } { "" } } */`
- `/* { dg-options "-march=rv64gc_zba -O2 -mabi=lp64 -mtune=rocket" } */`
- `/* { dg-final { check-function-bodies "**" "" } } */`

# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/target-attr-14.c

## Purpose
Validates per-function RISC-V target attributes, especially how `arch=`, `cpu=`, and `tune=` clauses override or merge with translation-unit defaults. The wrappers are intentionally simple so the checks focus on emitted `.option arch` state and instruction-selection differences such as `sh1add` versus shift-plus-add.

## Important APIs/Data Structures
- Test entry points: `foo, bar, foo_th`.
- Function target attributes under test: `arch=rv64gc_zba, arch=rv64gc_xtheadba`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc -O2 -mabi=lp64`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } { "-flto" } { "" } } */`.
- Attribute parser dependency: `arch=rv64gc_zba, arch=rv64gc_xtheadba`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { check-function-bodies "**" "" } } */, /* { dg-final { scan-assembler ".option arch, rv64i2p1_m2p0_a2p1_f2p2_d2p2_c2p0_zicsr2p0_zifencei2p0_zmmul1p0_zaamo1p0_zalrsc1p0_zca1p0_zcd1p0_zba1p0" } } */, /* { dg-final { scan-assembler ".option arch, rv64i2p1_m2p0_a2p1_f2p2_d2p2_c2p0_zicsr2p0_zifencei2p0_zmmul1p0_zaamo1p0_zalrsc1p0_zca1p0_zcd1p0_xtheadba1p0" } } */`. That puts the file on the boundary between attribute parsing, option canonicalization, and final instruction selection.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- These files sit at the interaction of TU-wide flags and per-function overrides, so changes in option precedence can alter both assembly and diagnostics.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-skip-if "" { *-*-* } { "-flto" } { "" } } */`
- `/* { dg-options "-march=rv64gc -O2 -mabi=lp64" } */`
- `/* { dg-final { check-function-bodies "**" "" } } */`
- `/* { dg-final { scan-assembler ".option arch, rv64i2p1_m2p0_a2p1_f2p2_d2p2_c2p0_zicsr2p0_zifencei2p0_zmmul1p0_zaamo1p0_zalrsc1p0_zca1p0_zcd1p0_zba1p0" } } */`
- `/* { dg-final { scan-assembler ".option arch, rv64i2p1_m2p0_a2p1_f2p2_d2p2_c2p0_zicsr2p0_zifencei2p0_zmmul1p0_zaamo1p0_zalrsc1p0_zca1p0_zcd1p0_xtheadba1p0" } } */`

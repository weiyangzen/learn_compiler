# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/target-attr-16.c

## Purpose
Validates per-function RISC-V target attributes, especially how `arch=`, `cpu=`, and `tune=` clauses override or merge with translation-unit defaults. The wrappers are intentionally simple so the checks focus on emitted `.option arch` state and instruction-selection differences such as `sh1add` versus shift-plus-add.

## Important APIs/Data Structures
- Test entry points: `target`.
- Function target attributes under test: `arch=+zba,+zbb, arch=+zbb,+zbb, arch=+zba, arch=+zbb`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv32gc_zba, -march=rv64gc_zba`.
- Harness mode and gating: `/* { dg-do compile { target { ! riscv_abi_e } } } */`.
- Attribute parser dependency: `arch=+zba,+zbb, arch=+zbb,+zbb, arch=+zba, arch=+zbb`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times ".option arch, rv32i2p1_m2p0_a2p1_f2p2_d2p2_c2p0_zicsr2p0_zifencei2p0_zmmul1p0_zaamo1p0_zalrsc1p0_zca1p0_zcd1p0_zcf1p0_zba1p0_zbb1p0" 4 { target { rv32 } } } } */, /* { dg-final { scan-assembler-times ".option arch, rv64i2p1_m2p0_a2p1_f2p2_d2p2_c2p0_zicsr2p0_zifencei2p0_zmmul1p0_zaamo1p0_zalrsc1p0_zca1p0_zcd1p0_zba1p0_zbb1p0" 4 { target { rv64 } } } } */`. That puts the file on the boundary between attribute parsing, option canonicalization, and final instruction selection.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- These files sit at the interaction of TU-wide flags and per-function overrides, so changes in option precedence can alter both assembly and diagnostics.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-options "-march=rv32gc_zba" { target { rv32 } } } */`
- `/* { dg-options "-march=rv64gc_zba" { target { rv64 } } } */`
- `/* { dg-final { scan-assembler-times ".option arch, rv32i2p1_m2p0_a2p1_f2p2_d2p2_c2p0_zicsr2p0_zifencei2p0_zmmul1p0_zaamo1p0_zalrsc1p0_zca1p0_zcd1p0_zcf1p0_zba1p0_zbb1p0" 4 { target { rv32 } } } } */`
- `/* { dg-final { scan-assembler-times ".option arch, rv64i2p1_m2p0_a2p1_f2p2_d2p2_c2p0_zicsr2p0_zifencei2p0_zmmul1p0_zaamo1p0_zalrsc1p0_zca1p0_zcd1p0_zba1p0_zbb1p0" 4 { target { rv64 } } } } */`

# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/target-attr-norelax.c

## Purpose
Validates per-function RISC-V target attributes, especially how `arch=`, `cpu=`, and `tune=` clauses override or merge with translation-unit defaults. The wrappers are intentionally simple so the checks focus on emitted `.option arch` state and instruction-selection differences such as `sh1add` versus shift-plus-add.

## Important APIs/Data Structures
- Test entry points: `foo1, foo2, main`.
- Other GCC attributes in play: `norelax`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv32gc, -march=rv64gc`.
- Harness mode and gating: `/* { dg-do compile { target { ! riscv_abi_e } } } */, /* { dg-skip-if "" { *-*-* } { "-flto" } { "" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times ".option push" 1 } } */, /* { dg-final { scan-assembler-times ".option norelax" 1 } } */, /* { dg-final { scan-assembler-times ".option pop" 1 } } */`. That puts the file on the boundary between attribute parsing, option canonicalization, and final instruction selection.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- These files sit at the interaction of TU-wide flags and per-function overrides, so changes in option precedence can alter both assembly and diagnostics.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-skip-if "" { *-*-* } { "-flto" } { "" } } */`
- `/* { dg-options "-march=rv32gc" { target { rv32 } } } */`
- `/* { dg-options "-march=rv64gc" { target { rv64 } } } */`
- `/* { dg-final { scan-assembler-times ".option push" 1 } } */`
- `/* { dg-final { scan-assembler-times ".option norelax" 1 } } */`
- `/* { dg-final { scan-assembler-times ".option pop" 1 } } */`

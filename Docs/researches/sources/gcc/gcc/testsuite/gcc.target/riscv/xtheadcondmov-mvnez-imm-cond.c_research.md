# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xtheadcondmov-mvnez-imm-cond.c

## Purpose
Covers conditional-move lowering for the `xtheadcondmov` extension. The wrappers encode equality, nonzero, register, and immediate variants so instruction selection can be pinned to the expected `th.mveqz` or `th.mvnez` forms.

## Important APIs/Data Structures
- Test entry points: `not_int_int, not_long_int, not_int_long, not_long_long`.
- Data shape is intentionally simple so code-generation differences are attributable to target options rather than library behavior.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 4 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv32gc_xtheadcondmov, -march=rv64gc_xtheadcondmov`.
- Harness mode and gating: `/* { dg-do compile { target { ! riscv_abi_e } } } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-Os" "-Og" "-Oz" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times "th.mvnez" 4 } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-options "-march=rv32gc_xtheadcondmov" { target { rv32 } } } */`
- `/* { dg-options "-march=rv64gc_xtheadcondmov" { target { rv64 } } } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-Os" "-Og" "-Oz" } } */`
- `/* { dg-final { scan-assembler-times "th.mvnez" 4 } } */`

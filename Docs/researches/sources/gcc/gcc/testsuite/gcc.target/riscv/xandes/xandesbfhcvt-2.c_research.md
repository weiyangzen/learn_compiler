# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xandes/xandesbfhcvt-2.c

## Purpose
Checks lowering of Andes BF16 conversion builtins. Each wrapper is a one-operation probe whose only purpose is to force the backend to emit the corresponding `nds.fcvt` instruction.

## Important APIs/Data Structures
- Test entry points: `nds_fcvt_bf16_s`.
- Backend-facing builtins/intrinsics: `__builtin_riscv_nds_fcvt_bf16_s`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv32gc_xandesbfhcvt -mabi=ilp32, -march=rv64gc_xandesbfhcvt -mabi=lp64`.
- Harness mode and gating: `/* { dg-do compile } */`.
- Backend entry points exercised directly: `__builtin_riscv_nds_fcvt_bf16_s`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. At the compiler boundary it drives target hooks through `__builtin_riscv_nds_fcvt_bf16_s`. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times {nds\.fcvt\.bf16\.s} 1 } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Builtin spelling, availability rules, or header prototypes are coupled to these checks; front-end and backend regressions can look similar.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv32gc_xandesbfhcvt -mabi=ilp32" { target { rv32 } } } */`
- `/* { dg-options "-march=rv64gc_xandesbfhcvt -mabi=lp64" { target { rv64 } } } */`
- `/* { dg-final { scan-assembler-times {nds\.fcvt\.bf16\.s} 1 } } */`

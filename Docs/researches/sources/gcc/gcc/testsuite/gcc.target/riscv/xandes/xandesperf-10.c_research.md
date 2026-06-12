# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xandes/xandesperf-10.c

## Purpose
Exercises Andes custom performance-extension builtins and their instruction mappings. The file keeps the wrappers minimal so the final assembler scans can attribute each observed `nds.*` mnemonic directly to the builtin under test.

## Important APIs/Data Structures
- Test entry points: `test_nds_ffb, test_nds_ffzmism, test_nds_ffmism, test_nds_flmism`.
- Backend-facing builtins/intrinsics: `__builtin_riscv_nds_ffb_32, __builtin_riscv_nds_ffzmism_32, __builtin_riscv_nds_ffmism_32, __builtin_riscv_nds_flmism_32`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv32gc_xandesperf -mabi=ilp32`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-require-effective-target rv32 } */`.
- Backend entry points exercised directly: `__builtin_riscv_nds_ffb_32, __builtin_riscv_nds_ffzmism_32, __builtin_riscv_nds_ffmism_32, __builtin_riscv_nds_flmism_32`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. At the compiler boundary it drives target hooks through `__builtin_riscv_nds_ffb_32, __builtin_riscv_nds_ffzmism_32, __builtin_riscv_nds_ffmism_32, __builtin_riscv_nds_flmism_32`. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times {nds\.ffb} 1 } } */, /* { dg-final { scan-assembler-times {nds\.ffzmism} 1 } } */, /* { dg-final { scan-assembler-times {nds\.ffmism} 1 } } */, /* { dg-final { scan-assembler-times {nds\.flmism} 1 } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Builtin spelling, availability rules, or header prototypes are coupled to these checks; front-end and backend regressions can look similar.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-require-effective-target rv32 } */`
- `/* { dg-options "-march=rv32gc_xandesperf -mabi=ilp32" } */`
- `/* { dg-final { scan-assembler-times {nds\.ffb} 1 } } */`
- `/* { dg-final { scan-assembler-times {nds\.ffzmism} 1 } } */`
- `/* { dg-final { scan-assembler-times {nds\.ffmism} 1 } } */`
- `/* { dg-final { scan-assembler-times {nds\.flmism} 1 } } */`

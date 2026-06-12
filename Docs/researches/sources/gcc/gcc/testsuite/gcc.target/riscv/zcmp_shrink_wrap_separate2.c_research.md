# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zcmp_shrink_wrap_separate2.c

## Purpose
Validates compressed prologue/epilogue generation for the Zcmp extension. The files force specific register-save patterns or shrink-wrapping opportunities and then inspect assembler and CFI output to ensure GCC chose the compressed stack-management form.

## Important APIs/Data Structures
- Test entry points: `calc_func`.
- Notable types/data structures: `struct, list_head_s`.
- External integration points referenced directly: `core_bench_state, core_bench_matrix, crcu16`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 4 conditional(s), 1 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-O2 -fno-shrink-wrap-separate -march=rv32imaf_zca_zcmp -mabi=ilp32f`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } {"-O0" "-O1" "-Os" "-Og" "-O3" "-Oz" "-flto"} } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler "cm\.push" } } */`.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Prologue/epilogue and CFI scans are brittle because unrelated frame-layout changes can perturb offsets without changing functional correctness.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options " -O2 -fno-shrink-wrap-separate -march=rv32imaf_zca_zcmp -mabi=ilp32f" } */`
- `/* { dg-skip-if "" { *-*-* } {"-O0" "-O1" "-Os" "-Og" "-O3" "-Oz" "-flto"} } */`
- `/* { dg-final { scan-assembler "cm\.push" } } */`

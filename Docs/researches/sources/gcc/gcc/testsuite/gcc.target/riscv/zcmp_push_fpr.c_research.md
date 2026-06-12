# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zcmp_push_fpr.c

## Purpose
Validates compressed prologue/epilogue generation for the Zcmp extension. The files force specific register-save patterns or shrink-wrapping opportunities and then inspect assembler and CFI output to ensure GCC chose the compressed stack-management form.

## Important APIs/Data Structures
- Test entry points: `d`.
- Backend-facing builtins/intrinsics: `__builtin_unwind_init`.
- Notable types/data structures: `struct, c`.
- External integration points referenced directly: `f`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64imafd_zicsr_zifencei_zca_zcmp -mabi=lp64d -Os`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } {"-O0" "-O1" "-O2" "-Og" "-O3" "-Oz" "-flto"} } */`.
- Backend entry points exercised directly: `__builtin_unwind_init`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. At the compiler boundary it drives target hooks through `__builtin_unwind_init`.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Builtin spelling, availability rules, or header prototypes are coupled to these checks; front-end and backend regressions can look similar.
- Prologue/epilogue and CFI scans are brittle because unrelated frame-layout changes can perturb offsets without changing functional correctness.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64imafd_zicsr_zifencei_zca_zcmp -mabi=lp64d -Os" } */`
- `/* { dg-skip-if "" { *-*-* } {"-O0" "-O1" "-O2" "-Og" "-O3" "-Oz" "-flto"} } */`

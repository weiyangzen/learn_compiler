# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zbb-strcmp-limit.c

## Purpose
Checks GCC's inline string optimizations when Zbb bit-manip instructions are available or deliberately disabled. The tests are written around builtin string calls and alignment assumptions so backend expansion can be measured through `orc.b` counts or absence thereof.

## Important APIs/Data Structures
- Test entry points: `my_str_cmp, my_str_cmp_const, my_strn_cmp, my_strn_cmp_const, my_strn_cmp_bounded`.
- Backend-facing builtins/intrinsics: `__builtin_assume_aligned, __builtin_strcmp, __builtin_strncmp`.
- Notable types/data structures: `long`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-minline-strcmp -minline-strncmp --param=riscv-strcmp-inline-limit=32 -march=rv32gc_zbb, -minline-strcmp -minline-strncmp --param=riscv-strcmp-inline-limit=32 -march=rv64gc_zbb`.
- Harness mode and gating: `/* { dg-do compile { target { ! riscv_abi_e } } } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-Os" "-Og" "-Oz" } } */`.
- Backend entry points exercised directly: `__builtin_assume_aligned, __builtin_strcmp, __builtin_strncmp`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. At the compiler boundary it drives target hooks through `__builtin_assume_aligned, __builtin_strcmp, __builtin_strncmp`. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times "orc.b\t" 10 { target { rv64 } } } } */, /* { dg-final { scan-assembler-times "orc.b\t" 18 { target { rv32 } } } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Builtin spelling, availability rules, or header prototypes are coupled to these checks; front-end and backend regressions can look similar.
- Inline string-expansion tests also depend on optimization heuristics and alignment assumptions, which may shift when middle-end cost models change.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-options "-minline-strcmp -minline-strncmp --param=riscv-strcmp-inline-limit=32 -march=rv32gc_zbb" { target { rv32 } } } */`
- `/* { dg-options "-minline-strcmp -minline-strncmp --param=riscv-strcmp-inline-limit=32 -march=rv64gc_zbb" { target { rv64 } } } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-Os" "-Og" "-Oz" } } */`
- `/* { dg-final { scan-assembler-times "orc.b\t" 10 { target { rv64 } } } } */`
- `/* { dg-final { scan-assembler-times "orc.b\t" 18 { target { rv32 } } } } */`

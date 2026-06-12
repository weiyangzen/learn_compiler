# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zbb_bswap16.c

## Purpose
Exercises instruction selection for the standard Zbb bit-manip extension. Each file encodes a small arithmetic, rotate, compare, or boolean idiom chosen to collapse into one or a few Zbb mnemonics with stable scan expectations.

## Important APIs/Data Structures
- Test entry points: `foo`.
- Backend-facing builtins/intrinsics: `__builtin_bswap16`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc_zbb -mabi=lp64d, -march=rv32gc_zbb -mabi=ilp32d`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } { "-O0" } } */`.
- Backend entry points exercised directly: `__builtin_bswap16`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. At the compiler boundary it drives target hooks through `__builtin_bswap16`. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler {\mrev8} } } */, /* { dg-final { scan-assembler {\msrli} } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Builtin spelling, availability rules, or header prototypes are coupled to these checks; front-end and backend regressions can look similar.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gc_zbb -mabi=lp64d" { target { rv64 } } } */`
- `/* { dg-options "-march=rv32gc_zbb -mabi=ilp32d" { target { rv32 } } } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" } } */`
- `/* { dg-final { scan-assembler {\mrev8} } } */`
- `/* { dg-final { scan-assembler {\msrli} } } */`

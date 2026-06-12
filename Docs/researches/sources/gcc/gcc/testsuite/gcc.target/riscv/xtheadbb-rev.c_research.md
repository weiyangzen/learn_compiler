# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xtheadbb-rev.c

## Purpose
Exercises instruction selection or feature-macro exposure for a T-Head RISC-V extension. Most files are compact wrappers chosen to produce one distinctive instruction family so the assembler scans can detect backend drift quickly.

## Important APIs/Data Structures
- Test entry points: `foo32, foo32_1, foo64, foo64_1`.
- Backend-facing builtins/intrinsics: `__builtin_bswap32, __builtin_bswap64`.
- Feature-macro contract: `__riscv_xlen` must be defined as expected.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 1 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv32gc_xtheadbb, -march=rv64gc_xtheadbb`.
- Harness mode and gating: `/* { dg-do compile { target { ! riscv_abi_e } } } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-O1" "-Og" } } */`.
- Backend entry points exercised directly: `__builtin_bswap32, __builtin_bswap64`.
- Preprocessor dependency on feature macros: `__riscv_xlen`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. At the compiler boundary it drives target hooks through `__builtin_bswap32, __builtin_bswap64`. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-times "th.rev\t" 2 { target { rv32 } } } } */, /* { dg-final { scan-assembler-times "th.revw\t" 2 { target { rv64 } } } } */, /* { dg-final { scan-assembler-times "th.rev\t" 2 { target { rv64 } } } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Feature-macro tests can fail due to naming-policy or `-march` canonicalization changes even when the underlying extension still works.
- Builtin spelling, availability rules, or header prototypes are coupled to these checks; front-end and backend regressions can look similar.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-options "-march=rv32gc_xtheadbb" { target { rv32 } } } */`
- `/* { dg-options "-march=rv64gc_xtheadbb" { target { rv64 } } } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-O1" "-Og" } } */`
- `/* { dg-final { scan-assembler-times "th.rev\t" 2 { target { rv32 } } } } */`
- `/* { dg-final { scan-assembler-times "th.revw\t" 2 { target { rv64 } } } } */`
- `/* { dg-final { scan-assembler-times "th.rev\t" 2 { target { rv64 } } } } */`

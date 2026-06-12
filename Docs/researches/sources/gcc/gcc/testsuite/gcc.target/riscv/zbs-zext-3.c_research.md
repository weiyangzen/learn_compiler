# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zbs-zext-3.c

## Purpose
Exercises single-bit set/clear/invert/extract idioms for the Zbs extension, including immediate forms, masking corner cases, and a few regressions where extra masking or missed combines used to appear in the generated code.

## Important APIs/Data Structures
- Test entry points: `add_to_hard_reg_set, remove_from_hard_reg_set`.
- Local macro layer: `ONE`.
- Feature-macro contract: `__riscv_xlen` must be defined as expected.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 2 loop construct(s), 1 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gcb -mabi=lp64d, -march=rv32gcb -mabi=ilp32`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-Og" } } */`.
- Preprocessor dependency on feature macros: `__riscv_xlen`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-not "and\t" } } */, /* { dg-final { scan-assembler-not "andn\t" } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Feature-macro tests can fail due to naming-policy or `-march` canonicalization changes even when the underlying extension still works.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gcb -mabi=lp64d" { target { rv64 } } } */`
- `/* { dg-options "-march=rv32gcb -mabi=ilp32" { target { rv32 } } } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-Og" } } */`
- `/* { dg-final { scan-assembler-not "and\t" } } */`
- `/* { dg-final { scan-assembler-not "andn\t" } } */`

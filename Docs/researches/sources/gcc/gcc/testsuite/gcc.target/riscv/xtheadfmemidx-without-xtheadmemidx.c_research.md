# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xtheadfmemidx-without-xtheadmemidx.c

## Purpose
Checks indexed memory addressing patterns for T-Head integer or floating-point memory extensions. The sources are shaped to probe pre/post update forms, scaled index modes, and interactions with related extensions such as `xtheadbb`, `xtheadfmv`, or `zfa`.

## Important APIs/Data Structures
- Test entry points: `foo`.
- Notable types/data structures: `union`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 2 conditional(s), 1 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc_xtheadfmemidx, -march=rv32gc_xtheadfmemidx`.
- Harness mode and gating: `/* { dg-do compile { target { ! riscv_abi_e } } } */, /* { dg-skip-if "" { *-*-* } { "-O0" "-O1" "-Og" } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. Success is consumed by follow-on body or assembler checks such as `/* { dg-final { scan-assembler-not "th.lrd\t" } } */`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-skip-if "" { *-*-* } { "-O0" "-O1" "-Og" } } */`
- `/* { dg-options "-march=rv64gc_xtheadfmemidx" { target { rv64 } } } */`
- `/* { dg-options "-march=rv32gc_xtheadfmemidx" { target { rv32 } } } */`
- `/* { dg-final { scan-assembler-not "th.lrd\t" } } */`

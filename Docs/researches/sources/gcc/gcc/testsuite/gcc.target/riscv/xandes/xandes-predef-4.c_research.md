# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xandes/xandes-predef-4.c

## Purpose
Validates that enabling an Andes vendor extension through `-march` exposes the matching predefined feature macro. The file acts as a compile-time contract test for macro naming rather than a runtime functional check.

## Important APIs/Data Structures
- Test entry points: `main`.
- Feature-macro contract: `__riscv_xandesvsintload` must be defined as expected.

## Control Flow
The file contains runtime logic instead of a pure compile probe. Across the visible code there are 0 loop construct(s), 2 conditional(s), 0 switch statement(s), and 0 ternary expression(s); those branches exist to cover correctness corner cases rather than to model a reusable algorithm.

## Dependencies
- Compiler options under test: `-march=rv64g_xandesvsintload -mabi=lp64`.
- Harness mode and gating: `/* { dg-do compile } */`.
- Preprocessor dependency on feature macros: `__riscv_xandesvsintload`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Feature-macro tests can fail due to naming-policy or `-march` canonicalization changes even when the underlying extension still works.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64g_xandesvsintload -mabi=lp64" } */`

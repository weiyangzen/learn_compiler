# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zawrs.c

## Purpose
Verifies extension visibility through predefined macros for recently added RISC-V ISA features. The file is a compile-time guard that fails immediately if the configured `-march` string does not surface the expected `__riscv_*` macro.

## Important APIs/Data Structures
- Test entry points: `foo`.
- Feature-macro contract: `__riscv_zawrs` must be defined as expected.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc_zawrs, -march=rv32gc_zawrs`.
- Harness mode and gating: `/* { dg-do compile { target { ! riscv_abi_e } } } */`.
- Preprocessor dependency on feature macros: `__riscv_zawrs`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Feature-macro tests can fail due to naming-policy or `-march` canonicalization changes even when the underlying extension still works.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-options "-march=rv64gc_zawrs" { target { rv64 } } } */`
- `/* { dg-options "-march=rv32gc_zawrs" { target { rv32 } } } */`

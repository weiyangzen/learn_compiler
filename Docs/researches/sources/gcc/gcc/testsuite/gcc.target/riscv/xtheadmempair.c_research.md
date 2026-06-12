# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xtheadmempair.c

## Purpose
Exercises paired load/store formation for the `xtheadmempair` extension. The tests look for profitable pairing in ordinary code and in more delicate contexts such as interrupt handlers or floating-point CSR save/restore sequences.

## Important APIs/Data Structures
- Test entry points: `foo`.
- Feature-macro contract: `__riscv_xtheadmempair` must be defined as expected.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv32gc_xtheadmempair, -march=rv64gc_xtheadmempair`.
- Harness mode and gating: `/* { dg-do compile { target { ! riscv_abi_e } } } */`.
- Preprocessor dependency on feature macros: `__riscv_xtheadmempair`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Feature-macro tests can fail due to naming-policy or `-march` canonicalization changes even when the underlying extension still works.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-options "-march=rv32gc_xtheadmempair" { target { rv32 } } } */`
- `/* { dg-options "-march=rv64gc_xtheadmempair" { target { rv64 } } } */`

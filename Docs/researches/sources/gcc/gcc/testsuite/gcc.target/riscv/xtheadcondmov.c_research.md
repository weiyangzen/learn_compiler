# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xtheadcondmov.c

## Purpose
Covers conditional-move lowering for the `xtheadcondmov` extension. The wrappers encode equality, nonzero, register, and immediate variants so instruction selection can be pinned to the expected `th.mveqz` or `th.mvnez` forms.

## Important APIs/Data Structures
- Test entry points: `foo`.
- Feature-macro contract: `__riscv_xtheadcondmov` must be defined as expected.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv32gc_xtheadcondmov, -march=rv64gc_xtheadcondmov`.
- Harness mode and gating: `/* { dg-do compile { target { ! riscv_abi_e } } } */`.
- Preprocessor dependency on feature macros: `__riscv_xtheadcondmov`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Feature-macro tests can fail due to naming-policy or `-march` canonicalization changes even when the underlying extension still works.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-options "-march=rv32gc_xtheadcondmov" { target { rv32 } } } */`
- `/* { dg-options "-march=rv64gc_xtheadcondmov" { target { rv64 } } } */`

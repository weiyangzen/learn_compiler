# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/ventana-16122.c

## Purpose
Preserves a small code pattern that previously triggered a RISC-V backend bug reported by Ventana. The expression mixes narrow signed types, xor, remainder, and equality so mis-handled promotion or folding changes are caught by continued compilation.

## Important APIs/Data Structures
- Test entry points: `f74`.
- Notable types/data structures: `signed`.
- External integration points referenced directly: `NG`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 1 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Harness mode and gating: `/* { dg-do compile { target { rv64 } } } */`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- `/* { dg-do compile { target { rv64 } } } */`

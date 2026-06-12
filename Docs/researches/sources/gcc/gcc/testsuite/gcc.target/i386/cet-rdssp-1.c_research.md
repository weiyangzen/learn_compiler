# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cet-rdssp-1.c

## Purpose
This file exercises Intel CET or shadow-stack related x86 code generation. Its purpose is to confirm that GCC emits, suppresses, or wires the expected control-flow protection instructions and metadata for the specific scenario encoded here.

## Important APIs/Data Structures
- Functions defined: `__attribute__`, `main`
- Builtins/intrinsics touched: `__builtin_ia32_incsspq`, `__builtin_ia32_rdsspq`, `__builtin_ia32_incsspd`, `__builtin_ia32_rdsspd`
- Relevant attributes: `__noreturn__`, `noinline, noclone`

## Control Flow
The file exposes a normal test-driver flow rooted at `main`, which sequences helper calls `test` before returning success or triggering a failure path.

## Dependencies
- Compiler options: `-O2 -fcf-protection -mshstk`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- It exercises x86-specific interfaces such as `__builtin_ia32_incsspq`, `__builtin_ia32_rdsspq`, `__builtin_ia32_incsspd`, `__builtin_ia32_rdsspd`, coupling the test to backend builtin or intrinsic support.

## Risks
- Runtime outcomes may depend on host CPU feature availability, library behavior, or floating-point environment details when the test is executed natively.

## Test/Build Signals
- Harness mode: `run`
- Primary options: `-O2 -fcf-protection -mshstk`

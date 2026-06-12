# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/simd_imm_mov.c

## Purpose
- This file is a GCC `compile-only code-generation test` under `gcc.target/aarch64/sve`, spanning 39 source line(s). It primarily targets targeted AArch64 SVE code-generation behavior.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Headers: `arm_neon.h`.
- Named functions: `t1`, `t2`, `t3`.
- Core scalar/vector types mentioned: `int`.

## Control Flow
- Visible entry points: t1, t2, t3.
- Syntactic control-flow markers in the source: 3 explicit return(s).
- Key helper/intrinsic calls appearing in expressions include __attribute__, vector_size.

## Dependencies
- The main external dependency is the GCC testsuite harness plus the specific AArch64/SVE backend mode implied by this compile-only code-generation test.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Primary options: `-O2`.
- Post-build checks present: `/* { dg-final { check-function-bodies "**" "" "" } } */`.

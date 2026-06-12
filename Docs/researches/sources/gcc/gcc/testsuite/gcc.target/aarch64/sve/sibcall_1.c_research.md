# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/sibcall_1.c

## Purpose
- This file is a GCC `compile-only code-generation test` under `gcc.target/aarch64/sve`, spanning 80 source line(s). It primarily targets Arm SVE ACLE intrinsic handling.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Macro layer: `SIMD`.
- Named functions: `base_to_base`, `base_to_simd`, `base_to_sve`, `sve_to_base`, `sve_to_simd`, `sve_to_sve`.
- SVE intrinsics/types used directly: `sve_to_base`, `sve_to_simd`, `sve_to_sve`.

## Control Flow
- Visible entry points: base_to_base, base_to_simd, base_to_sve, sve_to_base, sve_to_simd, sve_to_sve.
- Syntactic control-flow markers in the source: 9 explicit return(s).
- Key helper/intrinsic calls appearing in expressions include callee_base, callee_simd, callee_sve, simd_to_base, simd_to_simd, simd_to_sve.

## Dependencies
- The main external dependency is the GCC testsuite harness plus the specific AArch64/SVE backend mode implied by this compile-only code-generation test.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.
- Exercises the AArch64 SVE front end and backend together: ACLE intrinsic typing on the C side and instruction selection on the codegen side.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Primary options: `-O2`.
- Post-build checks present: `/* { dg-final { check-function-bodies "**" "" "" { target { le } } } } */`.

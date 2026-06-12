# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vcvt.c

## Purpose
This file is a self-contained runtime test for `vcvt` using the local AdvSIMD reference harness. It declares expected vectors, executes selected intrinsic variants, and checks the stored outputs against those tables.

## Important APIs/Data Structures
- Visible intrinsic entry points include `vcvt`.
- Expected-value fixtures are carried in symbols such as `expected_s`, `expected_u`, `expected`, `expected_vcvt_n_s`, `expected_vcvt_n_u`, `expected_vcvt_n`, `expected_rounding`, `expected_vcvt_n_rounding`, typically encoded as lane-wise hexadecimal results.
- Configuration macros `TEST_MSG` parameterize the shared test logic or identify the tested intrinsic family.
- Locally declared functions include `main`.
- Local input fixtures referenced in this file include `input`.

## Control Flow
- `main` runs the local `exec_*` helper once.
- The execution helper typically clears shared result buffers, loads source vectors from reference data or local literals, initializes comparison operands with `VDUP` or equivalent helpers, executes intrinsic calls across type/width variants, and checks the stored results against declared expectation tables.
- After the baseline path, the file adds explicit special-case blocks for rounding, zero-sign, NaN/Inf, or other edge values captured by extra expected tables.

## Dependencies
- Direct includes: `arm_neon.h`, `arm-neon-ref.h`, `compute-ref-data.h`, `math.h`.
- The runtime-oriented files depend on the local AdvSIMD reference harness headers for shared buffers, load/store helpers, and result checking macros.

## Integration Points
- This source integrates with the GCC AArch64 DejaGNU testsuite rather than production compiler code.
- It plugs into the shared AdvSIMD reference framework through `arm-neon-ref.h` and `compute-ref-data.h`, enabling consistent vector setup and result verification across many intrinsic families.
- Files with a visible `main` also integrate with the testsuite runtime driver, which treats a normal return as pass and `abort` or mismatched checks as failure.

## Risks
- Hex-encoded floating-point expectations are sensitive to architecture support, rounding mode assumptions, and exact intrinsic semantics for NaN, signed zero, and saturation-like edge cases.

## Test/Build Signals
- Runtime signal: the file builds an executable test and passes only if all explicit checks return normally.

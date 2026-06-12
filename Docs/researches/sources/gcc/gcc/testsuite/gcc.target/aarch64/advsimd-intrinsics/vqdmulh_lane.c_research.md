# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqdmulh_lane.c

## Purpose
- This file is a self-contained runtime test for `vqdmulh`, `vqdmulh_lane`. Unlike thin wrappers, it keeps the execution skeleton in the file itself and embeds the expected results locally. It also has explicit saturation-related subcases.
- It exists to validate concrete AdvSIMD behavior across selected widths and type families using the common reference harness macros.

## Important APIs/Data Structures
- Visible expected-data families: `expected`, `expected2`.
- Execution helpers in use: `VECT_VAR_DECL`, `DECL_VARIABLE`, `VLOAD`, `VDUP`, `CHECK`, `Set_Neon_Cumulative_Sat`.
- Local macro scaffolding includes `TEST_MSG`, `TEST_VQDMULH_LANE2`, `TEST_VQDMULH_LANE1`, `TEST_VQDMULH_LANE`, `TEST_MSG2` and function entry points `main`.

## Control Flow
- The file usually follows the same local pattern: declare vectors, clear results, load baseline inputs with `VLOAD` or synthesize them with `VDUP`, execute the intrinsic through a local `TEST_*` macro or direct call, store results, then compare them against embedded expected arrays.
- Because the logic is in this file, extra semantic phases such as negative-input handling, high-half merges, cumulative saturation, or alternative expected datasets are explicit and reviewable.
- An explicit `main` calls the local `exec_*` entry, so the source is directly runnable by the testsuite without another include layer.

## Dependencies
- Direct includes observed: `arm_neon.h`, `arm-neon-ref.h`, `compute-ref-data.h`.
- File-local target directives: No `dg-*` directives appear in the file body.
- The runtime harness depends on `arm-neon-ref.h` and `compute-ref-data.h` macros for declarations, loads, stores, and comparisons.

## Integration Points
- Integrates directly with GCC’s AArch64 AdvSIMD builtin exposure and the shared Neon reference-data harness.
- Files in this category often encode family-specific behavior that would be awkward to express through one of the generic templates, such as saturation flag management or mixed-width packing/unpacking.

## Risks
- Hand-maintained expected arrays and multi-phase setup code are error-prone, especially when the same intrinsic is tested across several width/type combinations.
- The test covers the scenarios encoded here, not the full state space; regressions outside the selected constants can still slip through.
- Macro-heavy local implementations are harder to refactor safely than ordinary straight-line test code.

## Test/Build Signals
- The file is a runtime test: it has a local `main`, uses `CHECK*` or related helpers, and may reset cumulative saturation state before sensitive operations.
- Build/test gating visible in the file body: No `dg-*` directives appear in the file body.

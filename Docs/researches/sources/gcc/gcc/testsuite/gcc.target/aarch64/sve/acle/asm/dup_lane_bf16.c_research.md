# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dup_lane_bf16.c

## Purpose
Checks lane-broadcast duplication for `dup_lane_bf16.c`. The file verifies when `svdup_lane_bf16` can become a direct `dup` from a vector lane and when a dynamic or oversized lane index must be implemented with `tbl`.

## Important APIs/data structures
Uses `svdup_lane_bf16` and overloaded `svdup_lane` through `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZX`. The key values are an input vector and either an immediate lane number or a scalar lane selector coming from `w0`.

## Control flow
The file starts with selector-from-register tests for tied and untied source vectors, then immediate-lane tests covering 0, boundary in-range values, and out-of-`dup`-encoding indices that must fall back to `tbl`. Directly encodable indices expect `dup z?.<shape>, z?.<shape>[lane]`; selectors outside that encoding range expect the compiler to materialize the index in a temporary vector and use `tbl`.

## Dependencies
All files include `test_sve_acle.h`, which defines `INVOKE` and the `TEST_*` macro wrappers used to build callable test functions in both `TEST_FULL` and overload modes. The leading `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the block comments become assembly regex expectations checked by the GCC testsuite harness. The split between `TEST_UNIFORM_ZX` and `TEST_UNIFORM_Z` matters because register-sourced indices and compile-time indices use different lowering paths.

## Integration points
These tests guard the ACLE lane-selection builtins that sit above the SVE permute backend. They specifically validate the crossover point where the compiler stops using a native lane form and switches to table lookup.

## Risks
The main risk is misencoding the lane number or choosing the wrong lowering strategy around boundary indices such as 7/8, 15/16, 31/32, 63/64, and 255. Tied vs untied cases also protect against accidental extra copies or source clobbering.

## Test/build signals
Compile-time only; every helper function is checked against its regex comment by `check-function-bodies`.

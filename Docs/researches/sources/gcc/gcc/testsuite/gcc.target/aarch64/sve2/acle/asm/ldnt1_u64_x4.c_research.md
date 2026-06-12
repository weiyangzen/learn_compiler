# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_u64_x4.c

## Purpose
This file validates unsigned 64-bit 4-register non-temporal tuple loads for SVE2.1. It checks that `svldnt1_u64_x4` and `svldnt1_x4` generate a valid `ldnt1d` tuple-load body over four destination registers.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` is the shared macro used to define and validate each case.
- The core types are `svuint64x4_t` and `uint64_t`.
- The tested APIs are `svldnt1_u64_x4`, `svldnt1_x4`, `svldnt1_vnum_u64_x4`, and `svldnt1_vnum_x4`.
- The file exercises 4-register tuple groups, `svcntd()` displacement scaling, predicates, and runtime tuple-number arithmetic.

## Control Flow
The file is a linear set of case functions after target setup. It covers base and indexed loads, large positive and negative tuple-number displacements, alternate destination groups, low-predicate remaps, and a complete `vnum` matrix including the runtime `x1` form.

## Dependencies
It depends on `test_sve_acle.h`, the SVE2.1 target-feature pragmas, and DejaGnu's body checker. No other source dependency appears in the file.

## Integration Points
The file integrates unsigned 64-bit tuple intrinsics with backend `ldnt1d` generation and with 4-register destination allocation rules. The typed and overloaded entry points are validated in parallel.

## Risks
Like the other x4 tuple tests, this file is sensitive to backend changes in grouping and large-offset legalization. Cases involving `z17`, `z22`, `m36`, and `vnum_x1` are the most likely to fail due to non-semantic code-shape changes.

## Test/Build Signals
The test assembles on `aarch64_asm_sve2p1_ok` targets and otherwise compiles only. Passing means `check-function-bodies` matches every expected non-ILP32 `ldnt1d` tuple-load body.

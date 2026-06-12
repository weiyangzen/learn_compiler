# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_u16_x4.c

## Purpose
This file validates unsigned 16-bit 4-register non-temporal tuple loads for GCC's SVE2.1 ACLE support. It ensures that `svldnt1_u16_x4` and `svldnt1_x4` emit a valid `ldnt1h` tuple-load body over four destination registers.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` builds and validates every per-case function.
- The central types are `svuint16x4_t` and `uint16_t`.
- The intrinsics under test are `svldnt1_u16_x4`, `svldnt1_x4`, `svldnt1_vnum_u16_x4`, and `svldnt1_vnum_x4`.
- The file exercises tuple register grouping, `svcnth()` displacement scaling, predicates, and runtime tuple numbers.

## Control Flow
The file is a linear catalog of test functions after target setup. It covers direct loads, indexed loads, large positive and negative VL multiples, unusual destination groups, predicate remaps, and a mirrored `vnum` suite for constant and runtime tuple numbers.

## Dependencies
Its only direct source dependency is `test_sve_acle.h`. Feature availability and output checking are supplied by the file directives and GCC's DejaGnu harness.

## Integration Points
This file verifies the integration of unsigned 16-bit tuple intrinsics with backend `ldnt1h` selection and with tuple register allocation for x4 results. The overloaded interface is checked alongside the typed interface in every case.

## Risks
The x4 shape increases sensitivity to backend regrouping and large-offset lowering differences. `z17`, `z22`, `m36`, and `vnum_x1` are the most likely cases to detect non-semantic code-shape changes.

## Test/Build Signals
Assembly is required on `aarch64_asm_sve2p1_ok` targets and compile-only fallback is used elsewhere. Success is a passing non-ILP32 `check-function-bodies` run for all expected `ldnt1h` tuple-load patterns.

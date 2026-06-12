# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_u16_x2.c

## Purpose
This file tests unsigned 16-bit 2-register non-temporal tuple loads. It verifies that `svldnt1_u16_x2` and `svldnt1_x2` lower to `ldnt1h` under the expected direct, indexed, displacement, and `vnum` conditions.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` is the local harness macro used throughout the file.
- The relevant types are `svuint16x2_t` and `uint16_t`.
- The tested APIs are `svldnt1_u16_x2`, `svldnt1_x2`, `svldnt1_vnum_u16_x2`, and `svldnt1_vnum_x2`.
- The address computations use tuple destinations, `pn` predicates, base pointers, and `svcnth()` offsets.

## Control Flow
Following target configuration, the file expands into a set of case functions. These cover base loads, register indexing, positive and negative VL-scaled displacements, destination tuple variations, predicate remapping for low `pn` values, and constant plus runtime `vnum` forms.

## Dependencies
It depends directly on `test_sve_acle.h` and on the surrounding DejaGnu and pragma configuration. No additional source file is referenced by the body.

## Integration Points
The file integrates the unsigned 16-bit ACLE family with the generic tuple-load checker and validates that the backend chooses `ldnt1h`. The overloaded intrinsic path is tested in lockstep with the typed path.

## Risks
As with the sibling 16-bit files, the main risk is backend code-shape drift rather than semantic drift. Predicate copies, offset normalization, and the variable `vnum_x1` path are the fragile points.

## Test/Build Signals
The test assembles when `aarch64_asm_sve2p1_ok` is present and otherwise uses compile-only fallback. The final `check-function-bodies` pass on non-ILP32 targets is the definitive result.

# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_f64_x4.c

## Purpose
This file validates the 4-register float64 variant of SVE2.1 non-temporal tuple loads. It ensures that `svldnt1_f64_x4` and `svldnt1_x4` map to `ldnt1d` over the correct register group and with the right address forms.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` emits the actual test functions and their body regexes.
- The relevant tuple and element types are `svfloat64x4_t` and `float64_t`.
- Tested APIs are `svldnt1_f64_x4`, `svldnt1_x4`, `svldnt1_vnum_f64_x4`, and `svldnt1_vnum_x4`.
- The file stresses 4-register tuple grouping, `svcntd()`-based offsets, predicate remapping, and a runtime `x1` tuple-number path.

## Control Flow
After target setup, the file is a linear series of generated test cases. It covers base and indexed loads, constant positive offsets up to `32 * svcntd()`, constant negative offsets down to `-36 * svcntd()`, unusual destination groups, `pn0` and `pn7` remaps, and parallel `vnum` cases for compile-time and runtime tuple numbers.

## Dependencies
Like the other tuple tests, it depends on `test_sve_acle.h`, the GCC ACLE frontend, target pragmas, and the DejaGnu body checker. There is no external runtime dependency because the test only examines emitted code.

## Integration Points
The main integration point is the backend's ability to preserve a legal 4-register tuple while still choosing `ldnt1d`. The file therefore checks both intrinsic lowering and a backend register-grouping constraint that is invisible at the C source level.

## Risks
This file is sensitive to allocator and lowering changes because the tuple spans four destination registers. Large-offset cases, destination groups like `z17` and `z22`, and runtime `vnum` arithmetic are the most exposed to non-semantic code-shape changes.

## Test/Build Signals
The DejaGnu directives require assembly when SVE2.1 assembly is available and compile otherwise. The final body check on non-ILP32 targets must find the expected `ldnt1d` tuple-load forms for all cases.

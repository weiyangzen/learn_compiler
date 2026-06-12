# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vld.c

## Purpose
This file validates LSX load-style intrinsics, including plain vector loads, indexed loads, and replicated loads that broadcast a loaded scalar lane across the whole vector. It checks that GCC maps each builtin to the correct load semantics.

## Important APIs/data structures
- `__lsx_vld`: base-plus-immediate 128-bit vector load.
- `__lsx_vldx`: base-plus-index 128-bit vector load.
- `__lsx_vldrepl_b`, `__lsx_vldrepl_h`, `__lsx_vldrepl_w`, `__lsx_vldrepl_d`: scalar load plus broadcast to all lanes at the given width.
- `__m128i`: source storage and expected result vector type.
- `ASSERTEQ_64(__LINE__, expected, actual)`: runtime result checker.

## Control flow
`main` initializes one `__m128i` object with a known payload and then runs a small sequence of load tests. For each intrinsic, it points the load at the same backing object, prepares the expected vector, calls the load builtin, and checks the returned value. The replicated-load cases are especially important because they validate both memory access width and the broadcast pattern.

## Dependencies
- `../simd_correctness_check.h` for the assertion helper.
- `<lsxintrin.h>` for load intrinsic declarations.
- DejaGNU options `-mlsx -w -fno-strict-aliasing`.

## Integration points
This test belongs to the LSX memory-access subset of the LoongArch GCC testsuite. It provides regression coverage for builtin expansion of direct loads and load-replicate operations, which are foundational for vectorized data movement.

## Risks
- The file tests only zero offsets and one simple replicate offset pattern, so it does not explore misalignment, negative offsets, or broader address-generation cases.
- Because the source object is itself a vector, the test validates builtin semantics but not interaction with ordinary C arrays or structs.
- As with the other files, the lane interpretation is encoded only through constants.

## Test/build signals
- Runtime success requires exact matches for `vld`, `vldx`, and all four replicate-load forms.
- Build success indicates the load intrinsics are recognized with LSX enabled.
- The replicate-load checks provide a compact but meaningful signal for correct load width selection and broadcast behavior.

# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vsetq_lane_su64.c

## Purpose
tests lane-set intrinsics that replace one vector lane with a scalar input. The wrapper body is intentionally minimal so any lowering issue is attributable to lane insertion rather than surrounding logic.

## Important APIs/Data Structures
- `vsetq_lane_u64`
- `vsetq_lane_s64`
- `uint64x2_t`
- `uint64_t`
- `int64x2_t`
- `int64_t`
- `uint64x2_t fn1 (uint64_t a, uint64x2_t b)`
- `uint64x2_t fn2 (uint64_t a, uint64x2_t b)`
- `int64x2_t fn3 (int64_t a, int64x2_t b)`
- `int64x2_t fn4 (int64_t a, int64x2_t b)`

## Control Flow
The file defines 4 thin wrapper function(s) (`fn1`, `fn2`, `fn3`, `fn4`) that pass their parameters almost directly into the target intrinsic family. This keeps optimization noise low and makes backend lowering easy to inspect.
Inline `check-function-bodies` expectations anchor the emitted assembly shape, including both the primary MVE opcode and any required predication scaffolding such as `vmsr p0` and `vpst`.
A negative assembler scan rejects `__ARM_undef`, guarding against fallback or unsupported lowering paths.

## Dependencies
- `arm_mve.h` supplies the MVE intrinsic declarations, overloaded aliases, vector typedefs, and predicate typedefs used by the test.
- Effective-target gate: `dg-require-effective-target arm_v8_1m_mve_ok `.
- Compile options: `dg-add-options arm_v8_1m_mve `; `dg-additional-options "-mfloat-abi=hard -O2" `.

## Integration Points
- The file participates in the GCC DejaGnu `gcc.target/arm/mve/intrinsics` compile-test matrix for Arm MVE.
- It cross-checks the typed intrinsic spellings and, where present, the overloaded alias forms: `vsetq_lane_u64`, `vsetq_lane_s64`.

## Risks
- The test is tightly coupled to exact assembler regexes. Backend refactors that preserve semantics but change mnemonic spelling, predication scaffolding, or formatting can still fail it.

## Test/Build Signals
- Variant classification: direct overload/codegen form.
- Wrapper count: 4; intrinsic call count: 2.
- Primary signals: `" "" } } */`; `vmov	d0, r0, r1`; `bx	lr`; `vmov	d1, r0, r1`; `check-function-bodies "**" ""`; `scan-assembler-not "__ARM_undef"`.

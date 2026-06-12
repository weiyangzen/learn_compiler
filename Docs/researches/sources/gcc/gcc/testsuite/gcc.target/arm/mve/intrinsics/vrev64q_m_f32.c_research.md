# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vrev64q_m_f32.c

## Purpose
tests 64-bit lane-reversal intrinsics across integer and floating-point vector types and verifies the expected `vrev64.*` opcode.

## Important APIs/Data Structures
- `vrev64q_m_f32`
- `vrev64q_m`
- `float32x4_t`
- `mve_pred16_t`
- `float32x4_t foo (float32x4_t inactive, float32x4_t a, mve_pred16_t p)`
- `float32x4_t foo1 (float32x4_t inactive, float32x4_t a, mve_pred16_t p)`

## Control Flow
The file defines 2 thin wrapper function(s) (`foo`, `foo1`) that pass their parameters almost directly into the target intrinsic family. This keeps optimization noise low and makes backend lowering easy to inspect.
Inline `check-function-bodies` expectations anchor the emitted assembly shape, including both the primary MVE opcode and any required predication scaffolding such as `vmsr p0` and `vpst`.
A negative assembler scan rejects `__ARM_undef`, guarding against fallback or unsupported lowering paths.

## Dependencies
- `arm_mve.h` supplies the MVE intrinsic declarations, overloaded aliases, vector typedefs, and predicate typedefs used by the test.
- Effective-target gate: `dg-require-effective-target arm_v8_1m_mve_fp_ok `.
- Compile options: `dg-add-options arm_v8_1m_mve_fp `; `dg-additional-options "-O2" `.

## Integration Points
- The file participates in the GCC DejaGnu `gcc.target/arm/mve/intrinsics` compile-test matrix for Arm MVE.
- It cross-checks the typed intrinsic spellings and, where present, the overloaded alias forms: `vrev64q_m_f32`, `vrev64q_m`.
- Expected backend touchpoints named by the file are: `vmsr`, `vpst`, `vrev64`.

## Risks
- The test is tightly coupled to exact assembler regexes. Backend refactors that preserve semantics but change mnemonic spelling, predication scaffolding, or formatting can still fail it.

## Test/Build Signals
- Variant classification: masked/inactive-lane form.
- Wrapper count: 2; intrinsic call count: 2.
- Primary signals: `" "" } } */`; `vmsr	p0, (?:ip|fp|r[0-9]+)(?:	@.*|)`; `vpst(?:	@.*|)`; `vrev64t.32	q[0-9]+, q[0-9]+(?:	@.*|)`; `check-function-bodies "**" ""`; `scan-assembler-not "__ARM_undef"`.

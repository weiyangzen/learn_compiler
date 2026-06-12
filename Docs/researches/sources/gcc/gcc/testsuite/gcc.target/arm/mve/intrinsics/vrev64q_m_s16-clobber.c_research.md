# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vrev64q_m_s16-clobber.c

## Purpose
tests 64-bit lane-reversal intrinsics across integer and floating-point vector types and verifies the expected `vrev64.*` opcode.

## Important APIs/Data Structures
- `vrev64q_m_s16`
- `vrev64q_m_f16`
- `int16x8_t`
- `mve_pred16_t`
- `float16x8_t`
- `int16x8_t foo (int16x8_t a, mve_pred16_t p)`
- `float16x8_t foo2 (float16x8_t a, mve_pred16_t p)`

## Control Flow
The file defines 2 thin wrapper function(s) (`foo`, `foo2`) that pass their parameters almost directly into the target intrinsic family. This keeps optimization noise low and makes backend lowering easy to inspect.

## Dependencies
- `arm_mve.h` supplies the MVE intrinsic declarations, overloaded aliases, vector typedefs, and predicate typedefs used by the test.
- Effective-target gate: `dg-require-effective-target arm_v8_1m_mve_fp_ok `.
- Compile options: `dg-add-options arm_v8_1m_mve_fp `; `dg-additional-options "-O2" `.

## Integration Points
- The file participates in the GCC DejaGnu `gcc.target/arm/mve/intrinsics` compile-test matrix for Arm MVE.
- It cross-checks the typed intrinsic spellings and, where present, the overloaded alias forms: `vrev64q_m_s16`, `vrev64q_m_f16`.

## Risks
- The test is tightly coupled to exact assembler regexes. Backend refactors that preserve semantics but change mnemonic spelling, predication scaffolding, or formatting can still fail it.
- The clobber variant is specifically intended to expose register-allocation or tied-operand regressions that simpler wrappers may miss.

## Test/Build Signals
- Variant classification: masked/inactive-lane form, register-pressure/clobber coverage variant.
- Wrapper count: 2; intrinsic call count: 2.
- Primary signals: successful compilation under the requested target and options.

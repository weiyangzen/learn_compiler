# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vsbcq_m_u32.c

## Purpose
tests subtract-with-carry intrinsics that consume carry state without a carry-out pointer. The family is slightly more sensitive than pure value-return intrinsics because it also exercises carry-state handling or pointer-updated outputs.

## Important APIs/Data Structures
- `vsbcq_m_u32`
- `vsbcq_m`
- `uint32x4_t`
- `unsigned`
- `mve_pred16_t`
- `uint32x4_t foo (uint32x4_t inactive, uint32x4_t a, uint32x4_t b, unsigned *carry, mve_pred16_t p)`
- `uint32x4_t foo1 (uint32x4_t inactive, uint32x4_t a, uint32x4_t b, unsigned *carry, mve_pred16_t p)`

## Control Flow
The file defines 2 thin wrapper function(s) (`foo`, `foo1`) that pass their parameters almost directly into the target intrinsic family. This keeps optimization noise low and makes backend lowering easy to inspect.
Inline `check-function-bodies` expectations anchor the emitted assembly shape, including both the primary MVE opcode and any required predication scaffolding such as `vmsr p0` and `vpst`.
A negative assembler scan rejects `__ARM_undef`, guarding against fallback or unsupported lowering paths.

## Dependencies
- `arm_mve.h` supplies the MVE intrinsic declarations, overloaded aliases, vector typedefs, and predicate typedefs used by the test.
- Effective-target gate: `dg-require-effective-target arm_v8_1m_mve_ok `.
- Compile options: `dg-add-options arm_v8_1m_mve `; `dg-additional-options "-O2 -fno-schedule-insns -fno-schedule-insns2" `.

## Integration Points
- The file participates in the GCC DejaGnu `gcc.target/arm/mve/intrinsics` compile-test matrix for Arm MVE.
- It cross-checks the typed intrinsic spellings and, where present, the overloaded alias forms: `vsbcq_m_u32`, `vsbcq_m`.
- Expected backend touchpoints named by the file are: `vmsr`, `vpst`.

## Risks
- The test is tightly coupled to exact assembler regexes. Backend refactors that preserve semantics but change mnemonic spelling, predication scaffolding, or formatting can still fail it.
- Carry-state handling and pointer-updated outputs make these cases sensitive to calling convention details in addition to opcode selection.

## Test/Build Signals
- Variant classification: masked/inactive-lane form.
- Wrapper count: 2; intrinsic call count: 2.
- Primary signals: `" "" } } */`; `vmrs	(?:ip|fp|r[0-9]+), FPSCR_nzcvqc(?:	@.*|)`; `bfi	(?:ip|fp|r[0-9]+), (?:ip|fp|r[0-9]+), #29, #1(?:	@.*|)`; `vmsr	FPSCR_nzcvqc, (?:ip|fp|r[0-9]+)(?:	@.*|)`; `vmsr	p0, (?:ip|fp|r[0-9]+)(?:	@.*|)`; `vpst(?:	@.*|)`; `vsbct.i32	q[0-9]+, q[0-9]+, q[0-9]+(?:	@.*|)`; `ubfx	(?:ip|fp|r[0-9]+), (?:ip|fp|r[0-9]+), #29, #1(?:	@.*|)`.

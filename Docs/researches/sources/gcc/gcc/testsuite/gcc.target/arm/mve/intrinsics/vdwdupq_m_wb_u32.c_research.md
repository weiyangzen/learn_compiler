# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vdwdupq_m_wb_u32.c

## Purpose
This file tests GCC's ARM MVE lowering and overload resolution for `vdwdupq_m_wb_u32`, `vdwdupq_m` under `arm_v8_1m_mve` with `"-O2"`.

## Important APIs/Data Structures
- Data types exercised: `uint32x4_t`, `uint32_t`, `mve_pred16_t`.
- Intrinsic entry points: `vdwdupq_m_wb_u32`, `vdwdupq_m`.
- `foo` returns `vdwdupq_m_wb_u32 (inactive, a, b, 1, p)` from signature `uint32x4_t foo(uint32x4_t inactive, uint32_t *a, uint32_t b, mve_pred16_t p)`.
- `foo1` returns `vdwdupq_m (inactive, a, b, 1, p)` from signature `uint32x4_t foo1(uint32x4_t inactive, uint32_t *a, uint32_t b, mve_pred16_t p)`.
- `foo2` returns `vdwdupq_m (inactive, a, 1, 1, p)` from signature `uint32x4_t foo2(uint32x4_t inactive, uint32_t *a, mve_pred16_t p)`.

## Control Flow
- The file is straight-line testsuite code: include header, declare tiny wrappers, then let `dg-final` directives inspect the generated assembly.
- `foo` has no local state or branches; it forwards its parameters directly into `vdwdupq_m_wb_u32 (inactive, a, b, 1, p)`.
- `foo1` has no local state or branches; it forwards its parameters directly into `vdwdupq_m (inactive, a, b, 1, p)`.
- `foo2` has no local state or branches; it forwards its parameters directly into `vdwdupq_m (inactive, a, 1, 1, p)`.
- Predicated variants rely on the compiler moving the predicate into `p0`, emitting `vpst`, and then issuing the predicated MVE instruction.
- Immediate/writeback forms also verify that literal operands are kept in the encoding shape expected by the regex, not expanded into a different helper sequence.

## Dependencies
- Includes `arm_mve.h` for ARM MVE vector types and intrinsic declarations.
- Uses DejaGnu effective-target gating: `dg-require-effective-target arm_v8_1m_mve_ok`.
- Relies on target-specific testsuite flags: `dg-add-options arm_v8_1m_mve`; `dg-additional-options "-O2"`.
- Depends on the testsuite `check-function-bodies` machinery interpreting the block comments as regexes over generated assembly.
- Wraps declarations in `extern "C"` so the same source works in C and C++ testsuite modes without mangling differences.

## Integration Points
- This source plugs into the GCC ARM MVE intrinsic testsuite, where the function bodies serve only as code-generation probes rather than runtime tests.
- Its main compiler integration point is the builtin mapping from `vdwdupq_m_wb_u32`, `vdwdupq_m` to the expected MVE instruction form.
- The regex comment blocks integrate with final assembly scanning; representative expected lines here include `vmsr	p0, (?:ip|fp|r[0-9]+)(?:	@.*|)`, `vpst(?:	@.*|)`, `vdwdupt.u32	q[0-9]+, (?:ip|fp|r[0-9]+), (?:ip|fp|r[0-9]+), #[0-9]+(?:	@.*|)`.

## Risks
- predication handling is central here; regressions can show up as missing `vmsr p0` / `vpst` setup or loss of inactive-lane semantics.
- the test depends on immediate or mode-specific encoding details, so changes in constant folding or builtin selection can break the expected pattern.
- overloaded aliases and constant forms are checked alongside the typed intrinsic, so name resolution and canonicalization must stay stable.
- the negative `__ARM_undef` scan guards against unsupported lowering paths; a target feature mismatch will fail late at assembly scan time.

## Test/Build Signals
- Target gate: `dg-require-effective-target arm_v8_1m_mve_ok`.
- Added options: `dg-add-options arm_v8_1m_mve`.
- Additional options: `dg-additional-options "-O2"`.
- Primary pass condition: `dg-final { check-function-bodies ... }` must match the emitted assembly for each helper function.
- Negative scan: assembler output must not contain `__ARM_undef`.
- Codegen signal under test: `vmsr`, `p0`, `r`, `vpst`, `vdwdupt.u32`, `q`.

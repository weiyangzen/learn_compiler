# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/set_neonq_u32.c

## Purpose
This file validates NEON-to-SVE lane replacement for `svuint32_t` using `svset_neonq_u32` and the overloaded `svset_neonq` form. The expected lowering is a fixed-length `ptrue` followed by `sel`, which models replacing the low NEON Q-width slice inside an SVE vector.

## Important APIs/Data Structures
- Macro scaffolding: `TEST_SET_NEONQ`. Each invocation pairs a typed ACLE intrinsic with its overloaded alias so the same codegen expectation covers both spellings.
- Intrinsics seen in this file: `svset_neonq_u32`, `svset_neonq`.
- Type surface: SVE/vector types `svuint32_t`; companion scalar/tuple/NEON types `uint32x4_t`.
- Key assembly markers in the regex comments: `ptrue`, `sel`.

## Control Flow
The two generated functions distinguish an untied destination (`*_z24`) from an in-place update (`*_z4`), so the same intrinsic is checked both with and without a destination/source overlap. Covered function labels: `set_neonq_u32_z24`, `set_neonq_u32_z4`.

## Dependencies
- The file includes only `test_sve_acle.h`; all executable test bodies are macro-generated from that header rather than handwritten in this source.
- DejaGnu directives present here: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.

## Integration Points
- This source plugs into GCC's AArch64 SVE ACLE assembly tests, so its real integration point is the compiler pipeline from ACLE builtin expansion through final instruction selection.
- The paired typed and overloaded calls make this file a regression guard for both the front-end overload resolver and the backend matcher that emits the final AArch64 SVE opcode form.

## Risks
- The file is narrowly focused on register-shape lowering, so a compiler could still mishandle values semantically in cases that preserve the same visible `sel`/`splice` skeleton.
- Regexes tied to exact temporary-copy structure can require updates when equally-correct register allocation strategies appear.

## Test/Build Signals
- This source expands to 2 macro-generated test function(s), and every one is consumed by `check-function-bodies` rather than by a runtime harness.
- Build/test gating comes from the embedded DejaGnu directives: { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.
- The regex comments are the strongest validation signal: if GCC emits a different opcode, predicate form, or address calculation than the one documented here, the testsuite match should fail.

# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/sqrt_f16.c

## Purpose
This file checks predicated square-root lowering for `svfloat16_t`. It exercises typed and overloaded forms across merge (`_m`), zeroing (`_z`), and don't-care (`_x`) variants, plus all-true `svptrue_*` calls that confirm predicate materialization around `fsqrt`.

## Important APIs/Data Structures
- Macro scaffolding: `TEST_UNIFORM_Z`. Each invocation pairs a typed ACLE intrinsic with its overloaded alias so the same codegen expectation covers both spellings.
- Intrinsics seen in this file: `svsqrt_f16_m`, `svsqrt_m`, `svsqrt_f16_z`, `svsqrt_z`, `svsqrt_f16_x`, `svsqrt_x`, `svptrue_b16`.
- Type surface: SVE/vector types `svfloat16_t`.
- Key assembly markers in the regex comments: `fsqrt`, `mov`, `movprfx`, `ptrue`.

## Control Flow
The file is organized by predication flavor: merge tests first, then zeroing tests, then `_x` tests, and finally `svptrue_*` smoke checks that ensure an all-true predicate path still emits the expected instruction sequence. Covered function labels: `sqrt_f16_m_tied12`, `sqrt_f16_m_tied1`, `sqrt_f16_m_tied2`, `sqrt_f16_m_untied`, `sqrt_f16_z_tied1`, `sqrt_f16_z_untied`, `sqrt_f16_x_tied1`, `sqrt_f16_x_untied`, `ptrue_sqrt_f16_x_tied1`, `ptrue_sqrt_f16_x_untied`.

## Dependencies
- The file includes only `test_sve_acle.h`; all executable test bodies are macro-generated from that header rather than handwritten in this source.
- DejaGnu directives present here: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.

## Integration Points
- This source plugs into GCC's AArch64 SVE ACLE assembly tests, so its real integration point is the compiler pipeline from ACLE builtin expansion through final instruction selection.
- The paired typed and overloaded calls make this file a regression guard for both the front-end overload resolver and the backend matcher that emits the final AArch64 SVE opcode form.
- Register-tied cases explicitly probe how temporary copies and `movprfx` interact with later SVE instructions, which makes the file sensitive to register allocation and peephole changes.

## Risks
- The test is sensitive to instruction scheduling and copy folding because the expected regex distinguishes plain `fsqrt` from `movprfx`-prefixed forms in tied and untied register cases.
- It only checks emitted instruction shape, not numerical corner cases such as NaNs, signed zero, or FP exception behavior.

## Test/Build Signals
- This source expands to 10 macro-generated test function(s), and every one is consumed by `check-function-bodies` rather than by a runtime harness.
- Build/test gating comes from the embedded DejaGnu directives: { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.
- The regex comments are the strongest validation signal: if GCC emits a different opcode, predicate form, or address calculation than the one documented here, the testsuite match should fail.

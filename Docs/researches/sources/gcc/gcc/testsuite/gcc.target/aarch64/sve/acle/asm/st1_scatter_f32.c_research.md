# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/st1_scatter_f32.c

## Purpose
This file validates scatter-store lowering for `svfloat32_t`. It checks vector-base addressing, scalar-base plus vector offset/index forms, immediate boundary cases, and explicit sign/zero-extension helper paths so that GCC selects `st1w` with the right addressing mode.

## Important APIs/Data Structures
- Macro scaffolding: `TEST_STORE_SCATTER_ZS`, `TEST_STORE_SCATTER_SZ`. Each invocation pairs a typed ACLE intrinsic with its overloaded alias so the same codegen expectation covers both spellings.
- Intrinsics seen in this file: `svst1_scatter_u32base_f32`, `svst1_scatter`, `svst1_scatter_u32base_offset_f32`, `svst1_scatter_offset`, `svst1_scatter_u32base_index_f32`, `svst1_scatter_index`, `svst1_scatter_s32offset_f32`, `svst1_scatter_u32offset_f32`, `svst1_scatter_s32index_f32`, `svst1_scatter_u32index_f32`.
- Type surface: SVE/vector types `svfloat32_t`; companion scalar/tuple/NEON types `svuint32_t`, `float32_t`, `svint32_t`.
- Key assembly markers in the regex comments: `st1w`, `mov`, `lsl`.

## Control Flow
The generated functions first cover vector-base scatter stores, then scalar-offset and scalar-index immediates, and finally the scalar-base plus vector offset/index families, including `svextw_*_x` helper-based sign and zero extension cases. Covered function labels: `st1_scatter_f32`, `st1_scatter_x0_f32_offset`, `st1_scatter_m4_f32_offset`, `st1_scatter_0_f32_offset`, `st1_scatter_5_f32_offset`, `st1_scatter_6_f32_offset`, `st1_scatter_7_f32_offset`, `st1_scatter_8_f32_offset`, `st1_scatter_124_f32_offset`, `st1_scatter_128_f32_offset`, `st1_scatter_x0_f32_index`, `st1_scatter_m1_f32_index`, `st1_scatter_0_f32_index`, `st1_scatter_5_f32_index`, `st1_scatter_31_f32_index`, `st1_scatter_32_f32_index`, `st1_scatter_x0_f32_s32offset`, `st1_scatter_f32_s32offset`, `st1_scatter_x0_f32_u32offset`, `st1_scatter_f32_u32offset`, `st1_scatter_x0_f32_s32index`, `st1_scatter_f32_s32index`, `st1_scatter_x0_f32_u32index`, `st1_scatter_f32_u32index`.

## Dependencies
- The file includes only `test_sve_acle.h`; all executable test bodies are macro-generated from that header rather than handwritten in this source.
- DejaGnu directives present here: `{ dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }`, `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }`.

## Integration Points
- This source plugs into GCC's AArch64 SVE ACLE assembly tests, so its real integration point is the compiler pipeline from ACLE builtin expansion through final instruction selection.
- The paired typed and overloaded calls make this file a regression guard for both the front-end overload resolver and the backend matcher that emits the final AArch64 SVE opcode form.

## Risks
- Coverage is structural rather than semantic: it proves selected scatter addressing modes and immediate boundaries, but it does not validate runtime memory behavior, aliasing, or fault handling.
- Files with `dg-skip-if` on `-DSTREAMING_COMPATIBLE` deliberately leave a streaming-compatible configuration untested, so backend regressions there would need coverage elsewhere.
- The `! ilp32` guard means ILP32 ABI behavior is out of scope for this file.

## Test/Build Signals
- This source expands to 24 macro-generated test function(s), and every one is consumed by `check-function-bodies` rather than by a runtime harness.
- Build/test gating comes from the embedded DejaGnu directives: { dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }; { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }.
- The regex comments are the strongest validation signal: if GCC emits a different opcode, predicate form, or address calculation than the one documented here, the testsuite match should fail.

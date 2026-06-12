# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/st1w_scatter_u64.c

## Purpose
This file validates scatter-store lowering for `svuint64_t`. It checks vector-base addressing, scalar-base plus vector offset/index forms, immediate boundary cases, and explicit sign/zero-extension helper paths so that GCC selects `st1w` with the right addressing mode.

## Important APIs/Data Structures
- Macro scaffolding: `TEST_STORE_SCATTER_ZS`, `TEST_STORE_SCATTER_SZ`. Each invocation pairs a typed ACLE intrinsic with its overloaded alias so the same codegen expectation covers both spellings.
- Intrinsics seen in this file: `svst1w_scatter_u64base_u64`, `svst1w_scatter`, `svst1w_scatter_u64base_offset_u64`, `svst1w_scatter_offset`, `svst1w_scatter_u64base_index_u64`, `svst1w_scatter_index`, `svst1w_scatter_s64offset_u64`, `svextw_s64_x`, `svextw_x`, `svst1w_scatter_u64offset_u64`, `svextw_u64_x`, `svst1w_scatter_s64index_u64`, `svst1w_scatter_u64index_u64`.
- Type surface: SVE/vector types `svuint64_t`; companion scalar/tuple/NEON types `svuint64_t`, `uint32_t`, `svint64_t`.
- Key assembly markers in the regex comments: `st1w`, `mov`, `lsl`.

## Control Flow
The generated functions first cover vector-base scatter stores, then scalar-offset and scalar-index immediates, and finally the scalar-base plus vector offset/index families, including `svextw_*_x` helper-based sign and zero extension cases. Covered function labels: `st1w_scatter_u64`, `st1w_scatter_x0_u64_offset`, `st1w_scatter_m4_u64_offset`, `st1w_scatter_0_u64_offset`, `st1w_scatter_5_u64_offset`, `st1w_scatter_6_u64_offset`, `st1w_scatter_7_u64_offset`, `st1w_scatter_8_u64_offset`, `st1w_scatter_124_u64_offset`, `st1w_scatter_128_u64_offset`, `st1w_scatter_x0_u64_index`, `st1w_scatter_m1_u64_index`, `st1w_scatter_0_u64_index`, `st1w_scatter_5_u64_index`, `st1w_scatter_31_u64_index`, `st1w_scatter_32_u64_index`, `st1w_scatter_x0_u64_s64offset`, `st1w_scatter_u64_s64offset`, `st1w_scatter_ext_u64_s64offset`, `st1w_scatter_x0_u64_u64offset`, `st1w_scatter_u64_u64offset`, `st1w_scatter_ext_u64_u64offset`, `st1w_scatter_x0_u64_s64index`, `st1w_scatter_u64_s64index`, `st1w_scatter_ext_u64_s64index`, `st1w_scatter_x0_u64_u64index`, `st1w_scatter_u64_u64index`, `st1w_scatter_ext_u64_u64index`.

## Dependencies
- The file includes only `test_sve_acle.h`; all executable test bodies are macro-generated from that header rather than handwritten in this source.
- DejaGnu directives present here: `{ dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }`, `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }`.

## Integration Points
- This source plugs into GCC's AArch64 SVE ACLE assembly tests, so its real integration point is the compiler pipeline from ACLE builtin expansion through final instruction selection.
- The paired typed and overloaded calls make this file a regression guard for both the front-end overload resolver and the backend matcher that emits the final AArch64 SVE opcode form.
- The `svextw_*_x` helper calls in the scatter variants also tie this file to extension-folding logic in address selection, not just to the store instruction itself.

## Risks
- Coverage is structural rather than semantic: it proves selected scatter addressing modes and immediate boundaries, but it does not validate runtime memory behavior, aliasing, or fault handling.
- Files with `dg-skip-if` on `-DSTREAMING_COMPATIBLE` deliberately leave a streaming-compatible configuration untested, so backend regressions there would need coverage elsewhere.
- The `! ilp32` guard means ILP32 ABI behavior is out of scope for this file.

## Test/Build Signals
- This source expands to 28 macro-generated test function(s), and every one is consumed by `check-function-bodies` rather than by a runtime harness.
- Build/test gating comes from the embedded DejaGnu directives: { dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }; { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }.
- The regex comments are the strongest validation signal: if GCC emits a different opcode, predicate form, or address calculation than the one documented here, the testsuite match should fail.

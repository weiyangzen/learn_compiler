# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/st1_scatter_u64.c

## Purpose
This file validates scatter-store lowering for `svuint64_t`. It checks vector-base addressing, scalar-base plus vector offset/index forms, immediate boundary cases, and explicit sign/zero-extension helper paths so that GCC selects `st1d` with the right addressing mode.

## Important APIs/Data Structures
- Macro scaffolding: `TEST_STORE_SCATTER_ZS`, `TEST_STORE_SCATTER_SZ`. Each invocation pairs a typed ACLE intrinsic with its overloaded alias so the same codegen expectation covers both spellings.
- Intrinsics seen in this file: `svst1_scatter_u64base_u64`, `svst1_scatter`, `svst1_scatter_u64base_offset_u64`, `svst1_scatter_offset`, `svst1_scatter_u64base_index_u64`, `svst1_scatter_index`, `svst1_scatter_s64offset_u64`, `svextw_s64_x`, `svextw_x`, `svst1_scatter_u64offset_u64`, `svextw_u64_x`, `svst1_scatter_s64index_u64`, `svst1_scatter_u64index_u64`.
- Type surface: SVE/vector types `svuint64_t`; companion scalar/tuple/NEON types `svuint64_t`, `uint64_t`, `svint64_t`.
- Key assembly markers in the regex comments: `st1d`, `mov`, `lsl`.

## Control Flow
The generated functions first cover vector-base scatter stores, then scalar-offset and scalar-index immediates, and finally the scalar-base plus vector offset/index families, including `svextw_*_x` helper-based sign and zero extension cases. Covered function labels: `st1_scatter_u64`, `st1_scatter_x0_u64_offset`, `st1_scatter_m8_u64_offset`, `st1_scatter_0_u64_offset`, `st1_scatter_9_u64_offset`, `st1_scatter_10_u64_offset`, `st1_scatter_11_u64_offset`, `st1_scatter_12_u64_offset`, `st1_scatter_13_u64_offset`, `st1_scatter_14_u64_offset`, `st1_scatter_15_u64_offset`, `st1_scatter_16_u64_offset`, `st1_scatter_248_u64_offset`, `st1_scatter_256_u64_offset`, `st1_scatter_x0_u64_index`, `st1_scatter_m1_u64_index`, `st1_scatter_0_u64_index`, `st1_scatter_5_u64_index`, `st1_scatter_31_u64_index`, `st1_scatter_32_u64_index`, `st1_scatter_x0_u64_s64offset`, `st1_scatter_u64_s64offset`, `st1_scatter_ext_u64_s64offset`, `st1_scatter_x0_u64_u64offset`, `st1_scatter_u64_u64offset`, `st1_scatter_ext_u64_u64offset`, `st1_scatter_x0_u64_s64index`, `st1_scatter_u64_s64index`, `st1_scatter_ext_u64_s64index`, `st1_scatter_x0_u64_u64index`, `st1_scatter_u64_u64index`, `st1_scatter_ext_u64_u64index`.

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
- This source expands to 32 macro-generated test function(s), and every one is consumed by `check-function-bodies` rather than by a runtime harness.
- Build/test gating comes from the embedded DejaGnu directives: { dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }; { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }.
- The regex comments are the strongest validation signal: if GCC emits a different opcode, predicate form, or address calculation than the one documented here, the testsuite match should fail.

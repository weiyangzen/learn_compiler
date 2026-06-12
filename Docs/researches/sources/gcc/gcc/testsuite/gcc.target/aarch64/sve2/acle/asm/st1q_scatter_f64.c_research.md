# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/st1q_scatter_f64.c

## Purpose
This source verifies SVE2.1 `st1q` scatter-store intrinsics for one element type. It ensures GCC preserves the distinction between vector base addresses, scalar base-plus-offset helpers, and signed versus unsigned vector offset/index forms.

## Important APIs/Data Structures
The primary test APIs are `svextw_s64_x`, `svextw_u64_x`, `svextw_x`, `svst1q_scatter`, `svst1q_scatter_index`, `svst1q_scatter_offset`, `svst1q_scatter_s64index_f64`, `svst1q_scatter_s64offset_f64`, and 5 more. The macro layer is `TEST_STORE_SCATTER_SZ` x6, `TEST_STORE_SCATTER_ZS` x9, with the first instantiation carrying types `svfloat64_t`, `svuint64_t`, `svst1q_scatter_u64base_f64 (p0, z1, z0)`, `svst1q_scatter (p0, z1, z0)`. The direct data structures are the SVE vector or tuple typedefs, scalar element typedefs, predicate operands (`p0` or `pn*` in the wrappers), and address inputs such as `x0`, `x1`, or `z1`. Expected backend operations appearing in the annotated assembly include `st1q`, `st1q`, `lsl`, `st1q`, `mov`, `st1q`, `mov`, `st1q`, `st1q`, `st1q`, and 14 more.

## Control Flow
After the target pragmas, the file walks through register-derived address forms `index`; then scalar and vector offset forms; then sign/zero-extension normalization before addressing; then scaled index forms in addition to raw byte offsets. Each comment block specifies the expected assembly regex, and the following test macro emits a wrapper whose body is checked by the DejaGnu harness.

## Dependencies
Direct dependencies are `test_sve_acle.h` for wrapper-generation macros and generic/overloaded ACLE spellings; `#pragma GCC target "+sve2p1"` to force the instruction set under test; a DejaGnu skip on `-DSTREAMING_COMPATIBLE`, which keeps these files out of the streaming-compatible configuration; DejaGnu `check-function-bodies` support for regex matching of emitted assembly.

## Integration Points
Integration points include the GCC AArch64 ACLE testsuite pipeline, where each macro expansion becomes a standalone function body checked after compilation; the scatter intrinsic families that distinguish `u64base`, `*_offset`, and, for 64-bit element variants, `*_index` entry points; assembler acceptance on targets with SVE2.1 support and compile-only fallback on targets that lack that capability.

## Risks
Key risks are the file is a codegen-only regression test, so it does not validate runtime memory contents, aliasing, or fault behavior; the regexes are intentionally tied to specific instruction shapes, which makes them sensitive to benign backend rewrites even when semantics stay correct; body matching is suppressed for ILP32 configurations, leaving a coverage gap for that ABI variant; the streaming-compatible configuration is skipped here, so any SME streaming-mode interaction must be covered elsewhere; scatter cases are especially brittle because sign-extension, zero-extension, and index scaling can change spelling without changing the effective address.

## Test/Build Signals
DejaGnu directives: `{ dg-do assemble { target aarch64_asm_sve2p1_ok } }`, `{ dg-do compile { target { ! aarch64_asm_sve2p1_ok } } }`, `{ dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }`, `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }` | Wrapper count: `TEST_STORE_SCATTER_SZ` x6, `TEST_STORE_SCATTER_ZS` x9 | Function-body checks cover 15 wrappers, starting with `st1q_scatter_f64` and ending with `st1q_scatter_x0_f64_u64index`.

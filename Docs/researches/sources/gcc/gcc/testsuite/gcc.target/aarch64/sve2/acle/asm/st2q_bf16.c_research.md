# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/st2q_bf16.c

## Purpose
This source validates tuple stores through `svst2q*` and `svst2q_vnum*`. It exercises how GCC encodes two-register `st2q` groups across base, scaled-index, immediate-VL, and dynamic vector-number addressing.

## Important APIs/Data Structures
The primary test APIs are `svcnth`, `svst2q`, `svst2q_bf16`, `svst2q_vnum`, `svst2q_vnum_bf16`. The macro layer is `TEST_STORE` x23, with the first instantiation carrying types `svbfloat16x2_t`, `bfloat16_t`, `svst2q_bf16 (p0, x0, z0)`, `svst2q (p0, x0, z0)`. The direct data structures are the SVE vector or tuple typedefs, scalar element typedefs, predicate operands (`p0` or `pn*` in the wrappers), and address inputs such as `x0`, `x1`, or `z1`. Expected backend operations appearing in the annotated assembly include `st2q`, `st2q`, `st2q`, `st2q`, `st2q`, `incb`, `st2q`, `st2q`, `st2q`, `incb`, and 25 more.

## Control Flow
After the target pragmas, the file walks through base-address cases; then register-derived address forms `index`, `index2`, `index4`, `index8`; then positive immediate/VL-offset cases; then negative offset cases; then `vnum` overloads that restate the same coverage through vector-number indexing; then a final runtime `x1` case that checks dynamic scaling via `madd`, `mul`, or `cnt*` helpers. Each comment block specifies the expected assembly regex, and the following test macro emits a wrapper whose body is checked by the DejaGnu harness.

## Dependencies
Direct dependencies are `test_sve_acle.h` for wrapper-generation macros and generic/overloaded ACLE spellings; `#pragma GCC target "+sve2p1"` to force the instruction set under test; a DejaGnu skip on `-DSTREAMING_COMPATIBLE`, which keeps these files out of the streaming-compatible configuration; DejaGnu `check-function-bodies` support for regex matching of emitted assembly.

## Integration Points
Integration points include the GCC AArch64 ACLE testsuite pipeline, where each macro expansion becomes a standalone function body checked after compilation; the tuple-store lowering path for `svst2q` plus `svst2q_vnum` dynamic indexing; assembler acceptance on targets with SVE2.1 support and compile-only fallback on targets that lack that capability.

## Risks
Key risks are the file is a codegen-only regression test, so it does not validate runtime memory contents, aliasing, or fault behavior; the regexes are intentionally tied to specific instruction shapes, which makes them sensitive to benign backend rewrites even when semantics stay correct; some comments explicitly allow alternate constant-materialization strategies, so future backend changes can still trip the regex if they diverge outside the documented allowances; the streaming-compatible configuration is skipped here, so any SME streaming-mode interaction must be covered elsewhere.

## Test/Build Signals
DejaGnu directives: `{ dg-do assemble { target aarch64_asm_sve2p1_ok } }`, `{ dg-do compile { target { ! aarch64_asm_sve2p1_ok } } }`, `{ dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }`, `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }` | Wrapper count: `TEST_STORE` x23 | Function-body checks cover 23 wrappers, starting with `st2q_bf16_base` and ending with `st2q_vnum_bf16_x1`.

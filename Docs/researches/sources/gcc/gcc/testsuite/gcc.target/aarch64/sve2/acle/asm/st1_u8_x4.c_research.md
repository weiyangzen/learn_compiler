# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/st1_u8_x4.c

## Purpose
This source is a GCC AArch64 SVE2.1 code-generation test for contiguous `st1` tuple stores of unsigned 8-bit elements in `x4` groups. It verifies that the ACLE-specific overloads and the generic `svst1`/`svst1_vnum` forms lower to the expected `st1*` instruction shapes and accepted address calculations.

## Important APIs/Data Structures
The primary test APIs are `svcntb`, `svst1`, `svst1_u8_x4`, `svst1_vnum`, `svst1_vnum_u8_x4`. The macro layer is `TEST_STORE_COUNT` x34, with the first instantiation carrying types `svuint8x4_t`, `uint8_t`, `svst1_u8_x4 (pn8, x0, z0)`, `svst1 (pn8, x0, z0)`. The direct data structures are the SVE vector or tuple typedefs, scalar element typedefs, predicate operands (`p0` or `pn*` in the wrappers), and address inputs such as `x0`, `x1`, or `z1`. Expected backend operations appearing in the annotated assembly include `st1b`, `st1b`, `incb`, `st1b`, `incb`, `st1b`, `incb`, `st1b`, `st1b`, `st1b`, and 50 more.

## Control Flow
After the target pragmas, the file walks through base-address cases; then register-derived address forms `index`; then positive immediate/VL-offset cases; then negative offset cases; then high Z-register tuple remapping cases; then predicate-number remapping cases; then `vnum` overloads that restate the same coverage through vector-number indexing; then a final runtime `x1` case that checks dynamic scaling via `madd`, `mul`, or `cnt*` helpers. Each comment block specifies the expected assembly regex, and the following test macro emits a wrapper whose body is checked by the DejaGnu harness.

## Dependencies
Direct dependencies are `test_sve_acle.h` for wrapper-generation macros and generic/overloaded ACLE spellings; `#pragma GCC target "+sve2p1"` to force the instruction set under test; optional `+sme2` enablement when `STREAMING_COMPATIBLE` is defined; DejaGnu `check-function-bodies` support for regex matching of emitted assembly.

## Integration Points
Integration points include the GCC AArch64 ACLE testsuite pipeline, where each macro expansion becomes a standalone function body checked after compilation; the overload-resolution path between `svst1_<type>_xN` and generic `svst1`/`svst1_vnum` entry points; assembler acceptance on targets with SVE2.1 support and compile-only fallback on targets that lack that capability.

## Risks
Key risks are the file is a codegen-only regression test, so it does not validate runtime memory contents, aliasing, or fault behavior; the regexes are intentionally tied to specific instruction shapes, which makes them sensitive to benign backend rewrites even when semantics stay correct; some comments explicitly allow alternate constant-materialization strategies, so future backend changes can still trip the regex if they diverge outside the documented allowances; body matching is suppressed for ILP32 configurations, leaving a coverage gap for that ABI variant.

## Test/Build Signals
DejaGnu directives: `{ dg-do assemble { target aarch64_asm_sve2p1_ok } }`, `{ dg-do compile { target { ! aarch64_asm_sve2p1_ok } } }`, `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }` | Wrapper count: `TEST_STORE_COUNT` x34 | Function-body checks cover 34 wrappers, starting with `st1_u8_base` and ending with `st1_vnum_u8_x1`.

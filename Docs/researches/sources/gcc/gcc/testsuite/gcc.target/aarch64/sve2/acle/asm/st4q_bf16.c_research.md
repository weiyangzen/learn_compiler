# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/st4q_bf16.c

## Purpose
This file is a GCC AArch64 SVE2.1 ACLE assembly test for four-register quadword structured stores of `bfloat16_t` values using `svbfloat16x4_t`. It checks that `svst4q_bf16` and `svst4q_vnum_bf16` preserve the expected `st4q` opcode and addressing strategy for this element width.

## Important APIs and Data Structures
- Intrinsics under test: `svst4q_bf16` and `svst4q_vnum_bf16`, plus the overloaded aliases `svst4q` and `svst4q_vnum`.
- Tuple payload: `svbfloat16x4_t` carries 4 source Z registers of `bfloat16_t` elements and is passed through the harness as `z0` in each macro invocation.
- Width-specific VL helper: this file uses `svcnth()`-scaled pointer arithmetic for its immediate-offset cases, matching the `bf16` element width.
- Predicate and pointers come from `test_sve_acle.h`; the macro-expanded wrappers assume shared operands such as `p0`, `x0`, and `x1`.
- Harness macro: `TEST_STORE` binds each intrinsic call to a named wrapper function and to the regex comment that `check-function-bodies` validates.

## Control Flow
The file is declarative rather than algorithmic: each `TEST_STORE` invocation expands into a wrapper function, GCC compiles the wrapper, and the `dg-final` step matches the emitted body against the immediately preceding regex comment. The sequence covers base addressing, scaled register index variants (st4q_bf16_index, st4q_bf16_index2, st4q_bf16_index4, st4q_bf16_index8), VL-relative positive and negative offsets derived from `svcnth()`, mirrored `vnum` forms, and a final `_x1` register-placement case.
The explicit offset set in the direct forms is [-36, -32, -4, -3, -2, -1, 1, 2, 3, 4, 28, 32], and the `vnum` forms mirror [-36, -32, -4, -3, -2, -1, 0, 1, 2, 3, 4, 28, 32]. Those values exercise the boundary between encodable `mul vl` immediates and fallback address synthesis such as `incb`, `decb`, or `addvl`.

## Dependencies
- `test_sve_acle.h` is the immediate dependency. It provides the test macros, shared operand declarations, and assembly-body checking helpers used by this source.
- `#pragma GCC target "+sve2p1"` makes the file depend on SVE2.1-capable AArch64 ACLE support in GCC.
- A `dg-skip-if` rule disables this test when `-DSTREAMING_COMPATIBLE` is supplied, so its coverage is intentionally restricted to non-streaming builds.
- DejaGnu directives (`dg-do assemble`/`compile` and `dg-final`) integrate the file into the GCC testsuite and determine whether the test is expected to assemble directly or only compile on unsupported assemblers.

## Integration Points
- This file belongs to the same asm family but covers the four-register `st4q` lowering path for `bfloat16_t`.
- Each test pairs typed and overloaded intrinsic spellings, so the source exercises both ACLE overload resolution in the front end and instruction selection in the backend.
- The generated markdown report is a downstream research artifact only; it does not participate in the compiler build or test graph.

## Risks
- Several regexes explicitly allow alternative constant materialization patterns, so some backend regressions could still satisfy the permitted assembly shape.
- The file only checks generated assembly, not runtime correctness, memory contents, or ABI behavior for `svbfloat16x4_t` values.
- The final `_x1` case is a narrow register-placement smoke test; it does not exhaustively cover all high-register tuple layouts.

## Test and Build Signals
- DejaGnu mode: `dg-do assemble` on `aarch64_asm_sve2p1_ok`, otherwise `dg-do compile`, plus a skip when `STREAMING_COMPATIBLE` is defined.
- Final validation uses `check-function-bodies` with `-DCHECK_ASM`, so a pass means 31 wrapper functions matched their expected assembly regexes.
- High-signal case names here are st4q_bf16_base, st4q_bf16_index, st4q_bf16_index2, st4q_bf16_index4, st4q_bf16_index8 ... st4q_vnum_bf16_m3, st4q_vnum_bf16_m4, st4q_vnum_bf16_m32, st4q_vnum_bf16_m36, st4q_vnum_bf16_x1; failures in those groups usually identify whether the regression is in base/index addressing, VL-offset synthesis, `vnum` lowering, or special register handling.

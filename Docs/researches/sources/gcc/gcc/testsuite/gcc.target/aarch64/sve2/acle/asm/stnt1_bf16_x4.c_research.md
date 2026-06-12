# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/stnt1_bf16_x4.c

## Purpose
This file is a GCC AArch64 SVE2.1 ACLE assembly test for counted non-temporal stores of `bfloat16_t` data grouped as `x4` in `svbfloat16x4_t`. It ensures that `svstnt1_bf16_x4` and `svstnt1_vnum_bf16_x4` lower to `stnt1h` with valid counted-predicate and tuple-register handling.

## Important APIs and Data Structures
- Intrinsics under test: `svstnt1_bf16_x4` and `svstnt1_vnum_bf16_x4`, plus overloaded `svstnt1` and `svstnt1_vnum`.
- Tuple payload: `svbfloat16x4_t` holds 4 Z registers of `bfloat16_t` elements. Cases in this file intentionally pass tuples rooted at `z0`, `z17`, `z22`, and `z28` to probe encoding and move insertion.
- Width-specific VL helper: address-generation cases use `svcnth()` so the tested offsets scale in units appropriate for `bf16` elements.
- Counted predicates use `pn*` operands. The `pn0` and `pn7` cases expect a compiler-inserted `mov` into an encodable counted predicate register, while `pn15` checks the direct case.
- Harness macro: `TEST_STORE_COUNT` generates one wrapper per case and links the function body to the preceding regex comment for `check-function-bodies`.

## Control Flow
This source also has declarative control flow: macro-generated wrappers are compiled and then regex-matched by `check-function-bodies`. The case order covers base and indexed addresses, positive and negative VL-relative offsets from `svcnth()`, tuple-register allocation cases (stnt1_bf16_z17, stnt1_bf16_z22, stnt1_bf16_z28), counted-predicate allocation cases (stnt1_bf16_pn0, stnt1_bf16_pn7, stnt1_bf16_pn15), mirrored `vnum` forms, and a closing `_x1` destination-register smoke test.
The direct-form offset coverage is [-36, -32, -4, -3, -2, -1, 1, 2, 3, 4, 28, 32], while the `vnum` coverage is [-36, -32, -4, -3, -2, -1, 0, 1, 2, 3, 4, 28, 32]. The edge values are chosen to separate encodable `mul vl` displacements from situations that should force `incb`, `decb`, or `addvl`.

## Dependencies
- `test_sve_acle.h` is the immediate dependency. It provides the test macros, shared operand declarations, and assembly-body checking helpers used by this source.
- `#pragma GCC target "+sve2p1"` makes the file depend on SVE2.1-capable AArch64 ACLE support in GCC.
- When `STREAMING_COMPATIBLE` is defined, the file adds `#pragma GCC target "+sme2"`, so acceptance in that mode also depends on SME2-enabled compilation.
- The `check-function-bodies` assertion is gated to non-`ilp32` targets, which means ILP32 builds do not receive the same exact body match.
- DejaGnu directives (`dg-do assemble`/`compile` and `dg-final`) integrate the file into the GCC testsuite and determine whether the test is expected to assemble directly or only compile on unsupported assemblers.

## Integration Points
- This file belongs to the counted non-temporal store subset of the same asm family and covers `x4` groups of `bfloat16_t` elements.
- Each test pairs typed and overloaded intrinsic spellings, so the source exercises both ACLE overload resolution in the front end and instruction selection in the backend.
- Register-sensitive cases in this file (stnt1_bf16_z17, stnt1_bf16_z22, stnt1_bf16_z28, stnt1_bf16_pn0, stnt1_bf16_pn7, stnt1_bf16_pn15) integrate with GCC register allocation and operand-constraint handling, not just mnemonic selection.
- The generated markdown report is a downstream research artifact only; it does not participate in the compiler build or test graph.

## Risks
- The counted-predicate and tuple-register checks cover only a small sample of legal register numbers, so other allocation corner cases may still escape.
- The test validates opcode shape and address synthesis only; it cannot prove runtime non-temporal behavior, cache effects, or memory ordering.
- Because exact body checking is disabled on ILP32, ABI-specific regressions there may compile without being caught by these regexes.

## Test and Build Signals
- DejaGnu mode: `dg-do assemble` on `aarch64_asm_sve2p1_ok`, otherwise `dg-do compile`.
- Final validation uses `check-function-bodies` with `-DCHECK_ASM`, so a pass means 34 wrapper functions matched their expected assembly regexes.
- High-signal case names here are stnt1_bf16_base, stnt1_bf16_index, stnt1_bf16_1, stnt1_bf16_2, stnt1_bf16_3 ... stnt1_vnum_bf16_m3, stnt1_vnum_bf16_m4, stnt1_vnum_bf16_m32, stnt1_vnum_bf16_m36, stnt1_vnum_bf16_x1; failures in those groups usually identify whether the regression is in base/index addressing, VL-offset synthesis, `vnum` lowering, or special register handling.
- The optional `+sme2` enablement also makes build success a signal for streaming-compatible acceptance of the same intrinsic family.

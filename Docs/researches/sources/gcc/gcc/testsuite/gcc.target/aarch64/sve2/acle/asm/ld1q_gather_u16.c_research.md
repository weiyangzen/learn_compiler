# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1q_gather_u16.c

## Purpose
This file tests SVE2.1 quadword gather loads for unsigned 16-bit elements. It verifies that typed `svld1q_gather_*_u16` intrinsics and generic gather aliases lower to the expected `ld1q` forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` covers vector-of-base-address forms and `TEST_LOAD_GATHER_SZ` covers scalar-base plus vector offset/index forms.
- The core interfaces are `svuint16_t`, `uint16_t`, `svuint64_t`, `svint64_t`, `svld1q_gather_u64base_u16`, `svld1q_gather_u64base_offset_u16`, `svld1q_gather_u64base_index_u16`, `svld1q_gather_s64offset_u16`, `svld1q_gather_u64offset_u16`, `svld1q_gather_s64index_u16`, and `svld1q_gather_u64index_u16`.
- Tied and untied base-vector cases are separated by using `z0` or `z1`.

## Control Flow
- Assemble-only mode is used on `aarch64_asm_sve2p1_ok` targets and compile-only fallback elsewhere.
- `+sve2p1` is enabled and `STREAMING_COMPATIBLE` builds are skipped.
- Coverage spans tied/untied base-vector gathers, scalar offsets (`x0`, `-2,0,6`), scalar index forms (`x0`, `-1,0,5` scaled to `-2,0,10`), scalar-base plus signed/unsigned 64-bit vector offsets, and signed/unsigned 64-bit vector index forms. Tied vector-index paths are marked `xfail`.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's unsigned-halfword gather lowering and DejaGNU body-check helpers.

## Integration Points
- Confirms lowering from typed and generic unsigned-16 gather APIs to backend `ld1q`.
- Exercises 16-bit scaling through `lsl #1` and vector-side `add` preprocessing, plus tied/untied address-vector handling.

## Risks
- The explicit `xfail` entries for tied vector-index forms document known limitations rather than strict passing paths.
- Regressions can appear in gather overload resolution, size scaling, tied-register behavior, or backend pattern selection.

## Test/Build Signals
- Final validation is `check-function-bodies` with `-DCHECK_ASM` and an ILP32 exclusion.
- Passing means all non-`xfail` gather scenarios matched acceptable `ld1q` assembly.

# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1q_gather_u8.c

## Purpose
This file verifies SVE2.1 quadword gather loads for unsigned byte elements. It checks that typed `svld1q_gather_*_u8` intrinsics and generic gather aliases lower to the expected `ld1q` forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` is used for vector-of-base-address gathers and `TEST_LOAD_GATHER_SZ` for scalar-base plus vector-offset gathers.
- Main interfaces are `svuint8_t`, `uint8_t`, `svuint64_t`, `svint64_t`, `svld1q_gather_u64base_u8`, `svld1q_gather_u64base_offset_u8`, `svld1q_gather_s64offset_u8`, and `svld1q_gather_u64offset_u8`.
- The file distinguishes tied and untied address-vector use via `z0` and `z1`.

## Control Flow
- The source assembles only for `aarch64_asm_sve2p1_ok` and otherwise compile-checks only.
- `+sve2p1` is enabled and `STREAMING_COMPATIBLE` is skipped.
- Coverage is limited to tied/untied base-vector gathers, tied/untied scalar-offset gathers using `x0`, representative immediate offsets (`-16,0,16`), and scalar-base plus signed/unsigned 64-bit vector-offset gathers. There are no scalar-index or vector-index scenarios here.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's unsigned-byte gather lowering and DejaGNU assembly matcher.

## Integration Points
- Validates lowering from typed and generic unsigned-byte gather APIs to backend `ld1q`.
- Confirms that byte gathers use raw byte offsets without extra scaling and still preserve tied versus untied address-vector behavior.

## Risks
- Index-based regressions for unsigned-byte gathers are outside this file's scope because no index forms are tested.
- Failures here are more likely to indicate offset-form routing problems, tied-register hazards, or backend `ld1q` pattern mismatches.

## Test/Build Signals
- Final validation is `check-function-bodies` with `-DCHECK_ASM` and excludes ILP32.
- Passing means all covered byte gather offset scenarios matched acceptable `ld1q` assembly.

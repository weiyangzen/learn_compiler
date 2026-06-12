# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1q_gather_s8.c

## Purpose
This file validates SVE2.1 quadword gather loads for signed byte elements. It checks that typed `svld1q_gather_*_s8` intrinsics and generic gather aliases lower to the expected `ld1q` forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` is used for vector-of-base-address gathers and `TEST_LOAD_GATHER_SZ` for scalar-base plus vector-offset gathers.
- Key interfaces are `svint8_t`, `int8_t`, `svuint64_t`, `svint64_t`, `svld1q_gather_u64base_s8`, `svld1q_gather_u64base_offset_s8`, `svld1q_gather_s64offset_s8`, and `svld1q_gather_u64offset_s8`.
- The file explicitly distinguishes tied and untied use of the address-vector operand through `z0` and `z1`.

## Control Flow
- The file assembles only for `aarch64_asm_sve2p1_ok` and otherwise compile-checks only.
- `+sve2p1` is enabled and `STREAMING_COMPATIBLE` is skipped.
- Coverage is narrower than the wider-element gather files: it checks tied/untied base-vector gathers, tied/untied scalar-offset gathers using register `x0`, representative immediate offsets (`-16,0,16`), and scalar-base plus signed or unsigned 64-bit vector-offset gathers. There are no scalar-index or vector-index scenarios in this file.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's byte gather lowering and DejaGNU body matching.

## Integration Points
- Validates lowering from typed and generic byte gather APIs to backend `ld1q`.
- Exercises tied versus untied address-vector behavior and confirms that byte elements use raw byte offsets without extra scaling.

## Risks
- Because the file omits index-based gather forms entirely, regressions in byte gather indexing would not be caught here.
- Failures can still indicate issues in offset-form overload routing, tied-register handling, or backend `ld1q` pattern matching.

## Test/Build Signals
- Final validation is `check-function-bodies` with `-DCHECK_ASM` under `{ target { ! ilp32 } }`.
- Passing means all covered byte gather offset scenarios matched acceptable `ld1q` assembly.

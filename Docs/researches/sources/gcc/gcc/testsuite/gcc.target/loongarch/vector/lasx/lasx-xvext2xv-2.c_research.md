# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvext2xv-2.c

## Purpose
This file covers the unsigned `vext2xv` widening/extraction family. It validates `__lasx_vext2xv_hu_bu`, `__lasx_vext2xv_wu_bu`, `__lasx_vext2xv_du_bu`, `__lasx_vext2xv_wu_hu`, `__lasx_vext2xv_du_hu`, and `__lasx_vext2xv_du_wu`, focusing on zero-extension rather than sign-extension.

## Important APIs/Data Structures
- `__lasx_vext2xv_hu_bu`, `__lasx_vext2xv_wu_bu`, `__lasx_vext2xv_du_bu`: unsigned widening from bytes.
- `__lasx_vext2xv_wu_hu`, `__lasx_vext2xv_du_hu`: unsigned widening from halfwords.
- `__lasx_vext2xv_du_wu`: unsigned widening from words.
- `__m256i` vectors and `ASSERTEQ_64` drive all executed checks.

## Control Flow
- `main` walks linearly through many independent cases with one intrinsic invocation per block.
- The first half of the file emphasizes byte-source widening, then moves to halfword-source widening, and finishes with word-source widening.
- Inputs include zeros, `0xff`-heavy patterns, small positive constants, and mixed packed values chosen to reveal whether high bits are cleared during widening.
- Each case follows the same pattern: initialize input, initialize expected output, call intrinsic, assert exact match.

## Dependencies
- GCC test directive: `-mlasx -w -fno-strict-aliasing`.
- `<lasxintrin.h>` and `../simd_correctness_check.h`.
- Execution assumes a LASX-enabled LoongArch environment consistent with the GCC testsuite.

## Integration Points
- Serves as the unsigned companion to `lasx-xvext2xv-1.c`, together covering the signed/unsigned split of this intrinsic family.
- Verifies GCC preserves zero-extension semantics across several width transitions.
- The test is integrated into the standard GCC runtime-check style rather than an assembly scan or pattern match.

## Risks
- The file is large and generated-looking, which makes the semantic intent readable only through the intrinsic names and expected vectors.
- There are no comments identifying lane indices or extraction positions, so maintenance depends on careful manual interpretation.
- It proves result correctness for selected patterns only; it does not establish complete coverage of all lane positions or all immediacy/encoding edge cases.

## Test/Build Signals
- The compile signal is the LASX-specific `-mlasx` option.
- The runtime signal is simple: all `ASSERTEQ_64` checks must pass and `main` must return `0`.
- Repeated zero-extension-friendly expected values such as `0x000000ff` and `0x0000ffff` make the unsigned intent visible in the output data.

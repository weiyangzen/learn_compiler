# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/rotl-with-xvrotr-w.c

## Purpose
This wrapper ensures 32-bit lane rotate-left idioms are converted into LASX `xvrotr.w` sequences.

## Important APIs/Data Structures
- `#define VLEN 32`.
- `#include "../lsx/rotl-with-vrotr-w.c"`.

## Control Flow
- The preprocessed source becomes the shared rotate testcase configured for 256-bit LASX width.
- Final verification is done by assembly instruction counts.

## Dependencies
- Shared LSX rotate testcase body outside the listed sources.
- LASX compile flags and DejaGnu scan directives.

## Integration Points
- Covers the word-lane case in the LASX rotate-recognition family.
- Validates optimization rather than intrinsic semantics.

## Risks
- Local scope is only a thin option wrapper around another source.
- Correct but different codegen could fail the hardcoded instruction-count expectations.

## Test/Build Signals
- `scan-assembler-times "xvrotr\\.w" 2`.
- `scan-assembler-times "xvneg\\.w" 1`.
- Compile-only.

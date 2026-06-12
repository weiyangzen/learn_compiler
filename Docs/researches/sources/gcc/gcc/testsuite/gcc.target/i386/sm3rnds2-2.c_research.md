# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sm3rnds2-2.c

## Purpose
This runtime test validates the most complex SM3 intrinsic in the group, `_mm_sm3rnds2_epi32`, by modeling two rounds of the compression function in scalar code.

## Important APIs/Data Structures
Key helpers are `p0`, `ff`, `gg`, and `compute_sm3rnds2`. It uses `union128i_d` for packed state words and compares results with `check_union128i_d`.

## Control Flow
`sm3_test` initializes three source vectors and calls `_mm_sm3rnds2_epi32` with immediate `22`. The scalar reference unpacks the state, normalizes lane rotations expected by the instruction, derives the round constant from `imm & 0x3e`, performs two rounds in a loop, repacks the resulting state slice, and aborts on mismatch.

## Dependencies
It depends on `sm3-check.h`, `<x86intrin.h>`, and `<immintrin.h>`, plus the shared SM3 runtime harness.

## Integration Points
This file supplies the semantic half of the `vsm3rnds2` coverage that `sm3-1.c` only checks at the assembly level.

## Risks
The reference logic is dense and sensitive to round numbering, rotate counts, and lane order. Because the instruction takes an immediate, any mismatch in how the immediate is interpreted would cause hard-to-debug failures.

## Test/Build Signals
Success is a matching intrinsic/reference result on SM3-capable hardware, with no abort.

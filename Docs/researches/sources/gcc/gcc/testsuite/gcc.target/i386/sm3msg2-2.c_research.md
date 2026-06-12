# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sm3msg2-2.c

## Purpose
This runtime test validates `_mm_sm3msg2_epi32`, the second SM3 message expansion intrinsic, against a scalar reference model.

## Important APIs/Data Structures
Important pieces are `rol32`, `compute_sm3msg2`, `union128i_d`, and `check_union128i_d`. The reference computes words `w16` through `w19` from packed input words.

## Control Flow
`sm3_test` creates three input vectors, invokes `_mm_sm3msg2_epi32`, computes expected output with `compute_sm3msg2`, and aborts on mismatch. The reference routine unpacks four-word groups from the three source vectors and performs the schedule equations with rotate operations.

## Dependencies
It depends on `sm3-check.h`, x86 intrinsic headers, and the shared runtime harness behavior.

## Integration Points
This is the semantic companion to the compile-only lowering check in `sm3-1.c`, specifically covering the `msg2` intrinsic.

## Risks
The reference only models one concrete input and one vector width, so it is precise but narrow. Any shared helper bug in `rol32` or union layout affects the result.

## Test/Build Signals
Success is host-gated runtime completion with no abort after intrinsic/reference comparison.

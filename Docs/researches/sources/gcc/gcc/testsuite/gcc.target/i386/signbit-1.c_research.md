# Research: sources/gcc/gcc/testsuite/gcc.target/i386/signbit-1.c

## Purpose
This runtime regression for PR optimization/8746 checks that GCC handles sign-bit tests on masked `unsigned char` values correctly for ia32 tuned as `i586`.

## Important APIs/Data Structures
The important global is `unsigned char r0`, which preserves the masked value on one branch. `foo` computes `unsigned char r = x & 0xf0` and tests `r & 0x80`.

## Control Flow
`foo` masks the input, then returns `0` after storing `r` to `r0` if bit 7 is clear, or returns `1` otherwise. `main` passes `0x80` and aborts unless the result is `1`.

## Dependencies
It depends only on `abort` and on correct x86 optimization of narrow integer sign tests.

## Integration Points
This is a narrow semantic regression protecting against incorrect signedness or narrowing assumptions during optimization.

## Risks
The testcase is tiny and only probes one value, so it is good at catching the historical bug shape but weak as a general proof. Its target restriction suggests backend-specific prior behavior.

## Test/Build Signals
Success is runtime completion with `foo(0x80)` returning `1`.

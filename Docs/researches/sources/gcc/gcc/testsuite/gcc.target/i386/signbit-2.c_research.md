# Research: sources/gcc/gcc/testsuite/gcc.target/i386/signbit-2.c

## Purpose
This is the 16-bit analogue of `signbit-1.c`, checking correct optimization of a sign-bit test on an `unsigned short` masked from an `int`.

## Important APIs/Data Structures
The main global is `unsigned short r0`. `foo` computes `unsigned short r = x & 0xf000` and tests `r & 0x8000`.

## Control Flow
`foo` stores `r` and returns `0` when the high bit is clear, otherwise returns `1`. `main` passes `0x8000` and aborts if the result is anything other than `1`.

## Dependencies
Like the companion test, it depends on `abort` and on correct narrow-integer reasoning in the optimizer/backend.

## Integration Points
Together with `signbit-1.c` and `signbit-3.c`, it forms a small suite around sign-bit misoptimization on ia32.

## Risks
Coverage is intentionally narrow. It mainly protects one previously broken transformation rather than exercising a broad input space.

## Test/Build Signals
Success is runtime completion with no abort when built for ia32 at `-O1 -mtune=i586`.

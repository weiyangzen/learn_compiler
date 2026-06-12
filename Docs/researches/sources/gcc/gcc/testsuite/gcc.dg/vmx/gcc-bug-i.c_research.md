# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/gcc-bug-i.c

## Purpose
- Targets a stack-alignment bug that appeared when an inline function with a local union containing a vector was expanded into its caller.
- The goal is to ensure vector-containing locals keep 16-byte alignment even after inlining and frame sharing.

## Important APIs and Data Structures
- Inline helper `inline_me` uses a union `{ vector signed short v; signed short s[8]; }` to reinterpret vector lanes as scalars.
- Caller `foo` allocates a scalar `buffer[N]` array alongside the vector-derived result, increasing pressure on the caller frame layout.

## Control Flow
- On little-endian targets `inline_me` swaps bytes from lane `s[7]`; on other targets it returns `u.s[7]` directly.
- `foo` calls the inline helper once, then fills a recurrence buffer whose final value is checked by `test()` against `0x2b4e0`.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This integrates with inlining, local frame construction, union layout, and alignment rules for vector-containing temporaries.
- It is one of the stronger semantic regressions in the directory because the final scalar result depends on correct vector lane access after inlining.

## Risks
- The test checks one concrete vector input and one frame shape, so it does not exhaustively prove all inline-alignment scenarios.
- Behavior differs by endianness, which is intentional but means diagnosis must consider the active target mode.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- The `check()` on `foo(...) == 0x2b4e0` is a direct end-to-end guard against misaligned inline locals.

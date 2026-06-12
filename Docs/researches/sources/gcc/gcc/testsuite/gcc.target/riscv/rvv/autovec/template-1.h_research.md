# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/template-1.h

## Purpose
This header defines a small family of mixed-width store kernels that write two narrow interleaved constants and one wider scalar constant per iteration. It is a reusable source template for tests that care about mixed-width RVV autovectorization patterns.

## Important APIs/Data Structures
The exported functions are `foo0` through `foo5`. Each takes a narrow pointer `f`, a wider pointer `d`, and a trip count `n`, then writes `1` and `2` into adjacent `f` slots and `3` into the matching `d` slot.

## Control Flow
Every function is a single `for (int i = 0; i < n; ++i)` loop. The loop writes `f[i * 2 + 0]`, `f[i * 2 + 1]`, and `d[i]`, making the template useful for interleaved narrow stores paired with a scalar-width store.

## Dependencies
It depends on `stddef.h` and `stdint-gcc.h`. There is no include guard, which is consistent with a test header intended for single inclusion by generated wrappers.

## Integration Points
Although this subset does not list direct consumers, the header is clearly structured as a shared include for compile-only or run wrappers elsewhere in the GCC testsuite. The function naming and repetitive pattern are optimized for reuse.

## Risks
The lack of include guards means accidental multiple inclusion would redefine functions. The file also assumes the consuming test provides the right compile directives, since it contains none of its own.

## Test/Build Signals
This header has no local DejaGNU directives. The signal surface is the function family and its deliberately regular mixed-width memory access pattern.

# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-21.c

## Purpose
This compile-only test ensures GCC does not emit the SSE3 `fisttp` instruction when compiling x87 floating-point code with `-mno-sse3`.

## Important APIs/Data Structures
The main data structure is `struct foo { long a; long b; };`. The key external interfaces are `double c` and `unsigned long long baz(void)`.

## Control Flow
`walrus` calls `baz()`, computes a floating-point expression from `input->a`, `input->b`, and global `c`, converts the result to `unsigned long long`, adds it to the `baz` result, and returns whether the sum is nonzero. Because `-mfpmath=387` is set, the conversion path is expected to stay within x87-compatible instructions and avoid `fisttp`.

## Dependencies
It depends on x87 code generation, `-march=nocona`, and the explicit disabling of SSE3 and AVX.

## Integration Points
This regression sits at the boundary between front-end numeric conversions and backend instruction selection for x87 integer stores.

## Risks
The test only forbids one instruction mnemonic, so it does not fully specify the desired alternative sequence. It is also sensitive to subtle target default changes.

## Test/Build Signals
Success is compile-only generation with no `fisttp` in assembly.

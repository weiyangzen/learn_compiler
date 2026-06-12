# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/spill3.c

## Purpose
This is the heaviest VMX spill stress case in the set. It combines many vector, double, and integer locals with a stack-resident character buffer and two variadic calls to force aggressive register pressure and stack traffic.

## Important APIs/data structures
- `f()` declares 12 vector locals, 18 double locals, 19 integer locals, and a local `char buffer[23]`.
- Helpers `v()`, `d()`, and `i()` return zero vectors, zero doubles, and incrementing ints respectively.
- `g(vector unsigned char, ...)` is the variadic sink used to stress ABI lowering.

## Control flow
- `main()` calls `f()`.
- `f()` materializes all locals by repeated helper calls.
- The first variadic call is conditional on `d1l`; since `d()` returns zero, that path is normally skipped.
- The second variadic call always executes and mixes a vector argument, the local buffer pointer, many doubles, and many ints.

## Dependencies
- Requires `<altivec.h>` and backend support for concurrent vector, floating-point, integer, and stack-address arguments.
- Uses only local helpers; no harness assertions.

## Integration points
- Strongly targets register allocation and spill correctness, especially when local stack objects coexist with many live registers.
- The always-executed call with `buffer` also checks that ordinary pointer arguments remain correctly interleaved with vector/scalar varargs.

## Risks
- Lack of semantic checking means only structural/backend failures are observable.
- The skipped first call means one extreme call shape is compile-tested but not runtime-executed.

## Test/build signals
- Success is backend acceptance plus normal return from `main()`.
- The file is best read as a code-generation stress test rather than a functional VMX math test.

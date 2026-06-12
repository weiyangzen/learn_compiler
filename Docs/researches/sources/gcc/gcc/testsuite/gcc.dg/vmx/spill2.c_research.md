# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/spill2.c

## Purpose
This is a more mixed spill/ABI stress test than `spill.c`. It keeps vector, integer, and double temporaries live together across one large variadic call and one smaller mixed call.

## Important APIs/data structures
- Vector-return helpers mirror those in `spill.c`.
- Additional scalar helpers `d()` and `i()` return doubles and incrementing ints.
- `f()` interleaves scalar and vector local creation, then passes them to `g(vector unsigned char, ...)`.
- `i()` returns increasing non-zero values so the guarded large call is definitely taken.

## Control flow
- `main()` calls `f()`.
- `f()` creates scalar and vector locals in an order designed to pressure register allocation.
- Because `i1l` is non-zero, it performs the large variadic call containing vectors, ints, and doubles.
- It then performs a second, smaller variadic call with a different argument mix.

## Dependencies
- Depends on `<altivec.h>` plus correct PowerPC handling of scalar and VMX register classes in one call frame.
- No harness assertions; failure would appear as compile, ABI, or runtime instability.

## Integration points
- Probes GCC's interaction between vector spills and scalar ABI bookkeeping for variadic calls.
- The two call sites cover both heavy-argument and reduced-argument shapes.

## Risks
- As with other spill tests, silent value corruption may go undetected because `g()` does not inspect arguments.
- The test is still valuable because such bugs often manifest as backend ICEs, wrong stack layouts, or crashes.

## Test/build signals
- Runtime completion of `main()` without fault.
- Implicit signal is backend stability under mixed variadic argument pressure.

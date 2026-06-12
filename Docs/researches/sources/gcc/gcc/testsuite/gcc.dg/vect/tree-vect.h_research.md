# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/tree-vect.h

## Purpose
Provides the shared `check_vect` probe and `VECTOR_BITS` definition used by GCC vector tests so unsupported machines can skip cleanly instead of faulting on target-specific SIMD instructions.

## Important APIs/Data Structures
- The main callable surface is `check_vect()`, which is paired with `sig_ill_handler()` to downgrade illegal-instruction traps into clean testcase skips.
- Important compile-time data are the architecture feature macros, the x86 CPUID feature-bit checks, and `VECTOR_BITS`, which downstream tests use to size arrays and choose expectations for fixed-length versus variable-length vectors.

## Control Flow
- `check_vect()` installs a temporary `SIGILL` handler, executes one target-specific probe path, optionally queries CPUID on x86, and restores the default signal disposition before returning.
- Preprocessor branches select one probe sequence per architecture, so runtime control flow depends first on compile-time target macros and then, on x86, on the actual feature bits present at execution time.

## Dependencies
- Direct includes are `<signal.h>`.

## Integration Points
- Nearly every executable file in `gcc.dg/vect` includes this header and calls `check_vect()`, so changes here affect whether tests run, skip, or trap on every supported architecture.
- The `VECTOR_BITS` macro also feeds tests that size arrays or choose expectations based on vector length, especially for SVE or RVV variable-length configurations.

## Risks
- Vector-length-sensitive sizing or predicates make this testcase brittle across fixed-length and variable-length back ends; a valid optimization change can alter the observed loop or pack counts.
- A bug here can silently convert real failures into skips by exiting early, or it can produce spurious crashes if the feature probe no longer matches the compiler flags.

## Test/Build Signals
- The absence of `dg-do compile` means DejaGnu uses the default executable test flow for this source.
- Build and run behavior are signaled indirectly: if `check_vect()` misdetects support, downstream executable vector tests will skip unexpectedly or fault before their own assertions run.

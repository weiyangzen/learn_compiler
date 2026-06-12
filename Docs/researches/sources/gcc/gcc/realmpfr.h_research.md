# Research: sources/gcc/gcc/realmpfr.h

## Purpose
`realmpfr.h` is the bridge interface between GCC's internal `REAL_VALUE_TYPE` constants and MPFR/MPC arbitrary-precision math objects. It exposes conversion entry points and provides a small RAII wrapper to make MPFR temporaries safe in C++ code.

## Important APIs/Data Structures
- `class auto_mpfr`: stack-owned wrapper around `mpfr_t` with constructor-based initialization and destructor-based `mpfr_clear`.
- Deleted copy operations on `auto_mpfr`: prevents accidental shallow copies of MPFR storage.
- Deleted friend declarations for `mpfr_clear`, `mpfr_init`, and `mpfr_init2` on some GCC version ranges: defensive API misuse prevention around compiler bugs/limitations.
- Conversion APIs:
  - `real_from_mpfr (REAL_VALUE_TYPE *, mpfr_srcptr, tree, mpfr_rnd_t)`
  - `real_from_mpfr (REAL_VALUE_TYPE *, mpfr_srcptr, const real_format *, mpfr_rnd_t)`
  - `mpfr_from_real (mpfr_ptr, const REAL_VALUE_TYPE *, mpfr_rnd_t)`

## Control Flow
Callers either allocate a temporary `auto_mpfr` or pass an already-initialized `mpfr_t`. Conversion from GCC internal form to MPFR uses `mpfr_from_real`; conversion in the other direction uses one of the `real_from_mpfr` overloads, with either a `tree` type or an explicit `real_format *` controlling NaN formatting semantics. The header itself is thin; it standardizes lifecycle and function signatures while leaving conversion details to `realmpfr.cc`.

## Dependencies
- External libraries: `mpfr.h` and `mpc.h`.
- GCC floating-point representation from `real.h`.
- GCC tree typing because one overload selects the target format from a `tree` type.

## Integration Points
- Used by constant-folding and built-in math code that wants MPFR's precision while still returning GCC `REAL_VALUE_TYPE` values.
- Lets GCC code share one conversion layer instead of open-coding string or bit-level translation at each call site.
- The `auto_mpfr` helper is a general convenience for C++ code in GCC that manipulates MPFR intermediates.

## Risks
- MPFR objects require strict init/clear pairing; misuse outside `auto_mpfr` still depends on caller discipline.
- The API surface is intentionally narrow, so any caller that needs flags, exceptions, or extra precision tracking must manage that separately.
- The version-conditional deleted friends show sensitivity to compiler-version behavior; portability depends on those guards remaining accurate.

## Test/Build Signals
- Build requires MPFR and MPC headers/libraries to be available in the GCC configuration.
- The header contains no runtime checks or tests itself; its main safety signal is RAII lifetime management and compile-time deletion of invalid helper calls.
- Link-time correctness depends on `realmpfr.cc` providing the declared overload set.

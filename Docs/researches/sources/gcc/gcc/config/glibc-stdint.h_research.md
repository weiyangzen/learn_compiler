# Research: sources/gcc/gcc/config/glibc-stdint.h

## Purpose
This header centralizes GCC's target macro definitions for `<stdint.h>` integer typedef selection on glibc-, uClibc-, and optionally musl-based systems.

## Important APIs/Data Structures
- Compatibility toggles:
  - `OPTION_MUSL`
  - `OPTION_MUSL_P(opts)`
- Type-selection macros for the stdint family:
  - exact-width: `INT8_TYPE` through `UINT64_TYPE`
  - least-width: `INT_LEAST8_TYPE` through `UINT_LEAST64_TYPE`
  - fast-width: `INT_FAST8_TYPE` through `UINT_FAST64_TYPE`
  - pointer-sized: `INTPTR_TYPE`, `UINTPTR_TYPE`
  - signal type: `SIG_ATOMIC_TYPE`
- Many definitions branch on `LONG_TYPE_SIZE` and, for fast 16/32-bit types, on `OPTION_MUSL`.

## Control Flow
This file has no runtime flow. GCC's stdint header-generation logic expands these macros when synthesizing target `<stdint.h>` typedefs. The key decision points are:
- whether `LONG_TYPE_SIZE` is 64, affecting 64-bit exact/least/pointer types and fast integer choices
- whether musl mode is active, which suppresses glibc-style use of `long` for `int_fast16_t` and `int_fast32_t`.

## Dependencies
- Assumes the including target configuration has provided `LONG_TYPE_SIZE`.
- Can be specialized by defining `OPTION_MUSL` / `OPTION_MUSL_P` before inclusion.
- Consumed by GCC runtime/header-generation machinery rather than by standalone C code.

## Integration Points
- Shared by multiple GNU-like targets to avoid duplicating stdint type policy.
- Bridges target ABI settings and libc flavor into the public typedefs users observe in `<stdint.h>`.
- The musl comments show that this same header is reused outside pure glibc configurations when the option macros are set appropriately.

## Risks
- Incorrect `LONG_TYPE_SIZE` or musl-option plumbing would leak directly into public ABI typedefs.
- The fast-type policy intentionally diverges for musl; targets reusing this header need to ensure that behavior matches libc expectations.
- Because this is macro-only configuration, mistakes often surface indirectly in user headers or ABI tests rather than local compilation.

## Test/Build Signals
- Header-generation or libc-ABI tests that inspect typedef spellings are the main signals.
- Compile failures would occur if an includer forgot to define core size macros expected by these expressions.

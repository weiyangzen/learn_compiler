# Research: sources/gcc/gcc/inchash.cc

## Purpose
`inchash.cc` provides the non-inline part of GCC's incremental hashing utility. The file is intentionally small: it exists mainly to keep `real.h` out of `inchash.h` while still allowing `inchash::hash` to absorb `real_value` instances.

## Important APIs/Data Structures
- `inchash::hash::add_real_value(const real_value &v)`
  - The file's only function.
  - Serializes a `real_value` into the ongoing hash state by feeding structural fields and significand words into the generic incremental hash machinery declared in `inchash.h`.
- `real_value`
  - Not defined here, but the function depends on its classification fields such as `cl`, `sign`, `decimal`, `signalling`, `canonical`, exponent access via `REAL_EXP`, and significand array `sig`.

## Control Flow
`add_real_value` first hashes the classification and sign. It then switches on `v.cl`:
- `rvc_zero` and `rvc_inf`: classification and sign are sufficient, so hashing ends early.
- `rvc_normal`: hashes decimal-mode state and exponent, then falls through to hash the significand words.
- `rvc_nan`: hashes signalling and canonical flags; canonical NaNs stop early, while non-canonical NaNs continue to hash payload words.
- default: calls `gcc_unreachable()` because all real-value classes are expected to be covered.

After the switch, the function hashes each `sig[i]` word for `i in [0, SIGSZ)`.

## Dependencies
- Build-mode split on `GENERATOR_FILE` chooses `bconfig.h` vs `config.h`.
- Uses `system.h`, `coretypes.h`, `real.h`, and `inchash.h`.
- Relies on inline methods from `inchash::hash` such as `add_int` and `add_hwi`.

## Integration Points
- Extends the `inchash::hash` class declared in `inchash.h`.
- Allows code that hashes GCC IR or semantic objects to incorporate floating-point constants without exposing `real.h` to every includer of the hash header.
- The representation-sensitive hashing means any consumer comparing hashes across runs is implicitly tied to GCC's `real_value` encoding choices.

## Risks
- Hash stability depends on the exact serialized `real_value` fields; changing that representation changes hashes.
- Canonical vs non-canonical NaN handling is deliberately asymmetric, which is correct for payload-sensitive hashing but can surprise callers expecting semantic equality rather than structural equality.
- `gcc_unreachable()` means a newly added `real_value` class requires an update here or the compiler can hit an internal error.

## Test/Build Signals
- This file has no standalone tests in view; validation is indirect through code paths that use incremental hashing of real constants.
- Compile-time dependency on `real.h` is deliberate and narrow; missing `REAL_EXP`, `SIGSZ`, or enum values will fail the build.
- The function is simple enough that ICEs from `gcc_unreachable()` or unexpected hash churn in dependent subsystems are the main runtime signals.

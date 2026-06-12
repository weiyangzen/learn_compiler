# Research: sources/gcc/gcc/d/d-longdouble.cc

## Purpose
This file implements the D frontend's `longdouble` software-emulation wrapper using GCC `real_value` operations. It supplies conversions and arithmetic for frontend constant evaluation in terms of the target's `long double` mode.

## Important APIs/data structures
- Normalization/construction: `longdouble::normalize`, `set(real_value&)`, integer/bool `set(...)` overloads.
- Integer/bool extraction: `to_int`, `to_uint`, `to_bool`.
- Arithmetic: `add`, `sub`, `mul`, `div`, `mod`, `neg`.
- Comparison: `cmp`, `equals`.
- Underlying data is GCC `real_value`, accessed through `rv()`.

## Control flow
Most methods are thin wrappers over GCC real-number helpers. `normalize()` truncates the stored value to `TYPE_MODE(long_double_type_node)`. Integer setters create `real_value` values via `real_from_integer`, with 32-bit overloads using `double` mode and 64-bit overloads using `long double` mode. Arithmetic methods allocate a temporary, call `real_arithmetic`, then normalize. `mod()` contains explicit special-case control flow for division by zero, infinities, and zero dividends before implementing remainder as `x - trunc(x / r) * r`.

## Dependencies
- DMD type declarations from `dmd/mtype.h`.
- GCC real-number and type-mode facilities from `tree.h`, `fold-const.h`, `stor-layout.h`, and `diagnostic.h`.
- Local declarations from `d-tree.h` and `longdouble.h`.

## Integration points
- Used by frontend constant-evaluation code through the `longdouble` abstraction.
- Shares target floating-mode assumptions with `d-ctfloat.cc`.

## Risks
- The 32-bit integer setters use `double_type_node` mode rather than `long_double_type_node`; that is intentional in current code but worth scrutiny because it bakes in a narrower initial mode.
- `mod()` has manual special-case logic and a comment noting NaN handling is incomplete.
- Correctness depends on GCC `real_value` semantics for the configured target long-double format.

## Test/build signals
- Compile-time arithmetic on `real`, `ifloat`, and related frontend constant values exercises this file.
- Edge-case tests around modulo, infinities, NaNs, and integer conversion are especially relevant.

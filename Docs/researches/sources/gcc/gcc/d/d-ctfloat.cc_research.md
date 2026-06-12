# Research: sources/gcc/gcc/d/d-ctfloat.cc

## Purpose
This file implements the DMD `CTFloat` backend interface using GCC's `real_value` arithmetic. It provides compile-time floating-point helpers needed by the frontend for parsing, formatting, arithmetic, classification, and hashing of `real_t` values.

## Important APIs/data structures
- `CTFloat::fabs`, `CTFloat::ldexp`: arithmetic helpers built on GCC `real_arithmetic` and `real_ldexp`.
- `CTFloat::isIdentical`, `CTFloat::isNaN`, `CTFloat::isSNaN`, `CTFloat::isInfinity`: classification/identity predicates.
- `CTFloat::parse(const char *buffer, bool &overflow)`: string-to-`real_t` parser using target `long double` mode.
- `CTFloat::sprint(char *buffer, d_size_t buf_size, char fmt, real_t r)`: decimal/hex formatting helper.
- `CTFloat::hash(real_t r)`: stable hash wrapper around GCC `real_hash`.
- Uses DMD `real_t` and GCC `real_value`.

## Control flow
Each interface method is a thin adapter. Arithmetic methods create a temporary `real_t`, invoke GCC real-number helpers, and normalize the result. Parsing uses `real_from_string3()` in `long_double_type_node` mode and reports overflow by comparing against `target.RealProperties.infinity`. Formatting dispatches between hexadecimal and decimal output; uppercase hex is post-processed manually.

## Dependencies
- DMD CT float interface in `dmd/root/ctfloat.h`.
- Target floating properties via `dmd/target.h`.
- GCC real-number support exposed through `tree.h` and global type nodes like `long_double_type_node`.

## Integration points
- Used by frontend CTFE/parsing code through the `CTFloat` interface, not directly by GCC lang hooks.
- Shares target mode assumptions with `d-longdouble.cc` and general type initialization.

## Risks
- Overflow detection is simplified to equality with target infinity and may not distinguish all non-representable cases.
- Decimal formatting hardcodes precision limits rather than deriving them from target characteristics.
- Behavior is only as correct as GCC `real_value` semantics for the configured `long double` mode.

## Test/build signals
- Floating literal parsing, CTFE math, NaN/Inf classification, and formatting tests are direct signals.
- Target changes in `long double` mode or real-value library behavior would show up here quickly in frontend constant-folding tests.

# Research: sources/gcc/gcc/m2/mc-boot/Glibm.h

## Purpose

`Glibm.h` provides the generated bootstrap interface to selected mathematical functions from libm. It gives Modula-2-generated code a consistent `libm_*` naming layer across `float`, `double`, and `long double` variants for common transcendental and rounding operations.

## Important APIs/data structures

- Trigonometric wrappers
  - `libm_sin`, `libm_sinl`, `libm_sinf`, `libm_cos*`, `libm_tan*`.
- Root/inverse trig wrappers
  - `libm_sqrt*`, `libm_asin*`, `libm_acos*`, `libm_atan*`, `libm_atan2*`.
- Exponential/logarithmic wrappers
  - `libm_exp*`, `libm_log*`, `libm_exp10*`, `libm_pow*`.
- Rounding wrappers
  - `libm_floor*`, `libm_ceil*`.

There are no custom structs; the file is a flat function surface.

## Control flow

The header has no executable control flow. Its role is to let generated code:

1. Choose the precision-specific math wrapper.
2. Call through `libm_*` rather than raw libc/libm symbols.
3. Keep numeric runtime dependencies centralized in the companion implementation.

## Dependencies

- Only the standard generated support headers and `bool`.
- No direct dependency on the rest of the compiler frontend is visible here.

## Integration points

- Numeric runtime code and generated expressions for real/long-real math are the likely consumers.
- `Gkeyc.cc` explicitly tracks usage of some host math names like `abs`, `sin`, `cos`, and `tan`, showing that emitted code and runtime wrappers must coordinate around these symbols.

## Risks

- The API covers a useful but incomplete libm subset; callers needing additional math functions must extend the wrapper layer.
- The file assumes the companion implementation preserves expected precision and host-libm behavior for each overload family.
- Naming consistency matters because generated code likely hardcodes these wrapper names.

## Test/build signals

- Link-time verification is important because headers alone do not prove the libm wrappers exist.
- Runtime tests should compare wrapper outputs against known values and edge cases across `float`, `double`, and `long double`.
- End-to-end compilation of generated code that performs math is the main integration signal.

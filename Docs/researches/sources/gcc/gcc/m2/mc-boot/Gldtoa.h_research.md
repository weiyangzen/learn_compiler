# Research: sources/gcc/gcc/m2/mc-boot/Gldtoa.h

## Purpose

`Gldtoa.h` mirrors `Gdtoa.h` for `long double` values. It exposes the bootstrap/runtime interface for parsing long-real literals from strings and formatting long-real values back into digit buffers with explicit decimal and sign metadata.

## Important APIs/data structures

- `typedef enum {ldtoa_maxsignificant, ldtoa_decimaldigits} ldtoa_Mode`
  - Formatting policy selector for long-double conversion.
- `long double ldtoa_strtold(void *s, bool *error)`
  - Parses a C string into `long double`, setting `error` for malformed or out-of-range input.
- `void *ldtoa_ldtoa(long double d, int mode, int ndigits, int *decpt, bool *sign)`
  - Formats a `long double` and returns a digit buffer plus decimal-point and sign metadata.

## Control flow

The interface implies the same bidirectional flow as the double variant:

1. String input enters through `ldtoa_strtold`.
2. Error state is reported separately from the numeric result.
3. Formatting requests pass precision/mode inputs and receive both a string and structural metadata through output parameters.

The API is likely designed to keep Modula-2 numeric handling independent of direct `printf`/`strtold` behavior.

## Dependencies

- `GSYSTEM.h`
- `config.h`, `system.h`, `<stdbool.h>`

There are no visible dependencies on other compiler subsystems in the header itself.

## Integration points

- Real-literal parsing paths for `LONGREAL` values can use `ldtoa_strtold`.
- Runtime or code-generation paths needing stable long-real string rendering can use `ldtoa_ldtoa`.
- The identical structure to `Gdtoa.h` strongly suggests shared implementation conventions and testing expectations.

## Risks

- The ownership/lifetime of the returned formatting buffer is not documented here.
- `mode` is an unrestricted `int`, so misuse is possible unless callers pass `ldtoa_Mode` values consistently.
- Long-double behavior is platform-sensitive; the interface abstracts that away, but accuracy and rounding still depend on the host implementation.

## Test/build signals

- Compile-time validation is limited to type and symbol visibility.
- Runtime tests should cover malformed input, underflow/overflow, negative values, and formatting precision boundaries.
- Cross-platform builds are especially important because `long double` width and formatting behavior vary more than `double`.

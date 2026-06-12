# Research: sources/gcc/gcc/m2/mc-boot/Gdtoa.h

## Purpose

`Gdtoa.h` is a small generated bridge exposing double-precision string conversion services to the Modula-2 runtime/compiler code. It standardizes both parsing from C strings into `double` and formatting from `double` back into digit buffers with explicit decimal-point metadata.

## Important APIs/data structures

- `typedef enum {dtoa_maxsignificant, dtoa_decimaldigits} dtoa_Mode`
  - Selects whether formatting requests significant digits or a fixed decimal-digit policy.
- `double dtoa_strtod(void *s, bool *error)`
  - Parses a C string to `double` and reports overflow/format failure through `error`.
- `void *dtoa_dtoa(double d, int mode, int ndigits, int *decpt, bool *sign)`
  - Converts a `double` to a returned character buffer, plus out-parameters describing decimal point position and sign.

## Control flow

There is no executable logic in the header, but the API implies a two-way numeric conversion flow:

1. Callers pass an address-like string pointer into `dtoa_strtod`.
2. Parsing returns a floating-point value and side-channel error status.
3. For emission, callers choose a `dtoa_Mode`, precision, and receive a raw digit string plus decimal/sign metadata from `dtoa_dtoa`.

This split avoids forcing Modula-2 callers to work directly with libc formatting rules.

## Dependencies

- `GSYSTEM.h`
  - Shared runtime/basic typedef layer for generated interfaces.
- `config.h`, `system.h`, `<stdbool.h>`
  - Standard GCC bootstrap support headers.

## Integration points

- Numeric literal parsing code can use `dtoa_strtod` when converting lexer text into internal real values.
- Output or runtime formatting code can use `dtoa_dtoa` to render reals in a controlled, language-neutral way.
- The parallel `Gldtoa.h` file shows this API family is mirrored for `long double`.

## Risks

- The returned pointer from `dtoa_dtoa` has no ownership documentation here, so callers must know the implementation contract.
- `mode` is typed as `int`, not `dtoa_Mode`, so invalid numeric values can be passed at compile time.
- Error reporting is out-of-band and optional; a null `error` pointer would hide parse failures if the implementation allows it.

## Test/build signals

- Compile-time validation is straightforward: consumers need only the shared support headers and an implementation exporting the two symbols.
- Link-time failures would surface immediately if the runtime conversion implementation is missing.
- Runtime tests should cover overflow, malformed input, negative values, rounding at precision boundaries, and consistency with `Gldtoa.h` for shared behavior.

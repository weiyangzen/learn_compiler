# Research: sources/gcc/libgcc/fixed-bit.c

## Purpose
`fixed-bit.c` is libgcc’s software fixed-point arithmetic and conversion engine. It is compiled repeatedly with different mode-selection macros so one generic implementation can provide arithmetic, saturating arithmetic, shifts, comparisons, and conversions for many `_Fract` and `_Accum` formats.

## Important APIs/data structures
- Arithmetic helpers include `FIXED_ADD`, `FIXED_SUB`, `FIXED_MULHELPER`, `FIXED_DIVHELPER`, `FIXED_NEG`, `FIXED_ASHLHELPER`, and `FIXED_CMP`.
- Saturating variants include `FIXED_SSADD`, `FIXED_USADD`, `FIXED_SSSUB`, `FIXED_USSUB`, `FIXED_SSMUL`, `FIXED_USMUL`, `FIXED_SSDIV`, `FIXED_USDIV`, `FIXED_SSNEG`, `FIXED_USNEG`, `FIXED_SSASHL`, and `FIXED_USASHL`.
- Conversion entry points are macro-generated names such as `FRACT`, `SATFRACT`, and related fixed/int/float conversion helpers selected by `FROM_*` and `TO_*`.
- `INTunion` from the header is used when the target lacks a naturally wider integer type and arithmetic must be synthesized from halves.

## Control flow
- Each exported routine starts by `memcpy`-ing the fixed-point object into an integer representation, performs integer arithmetic, then copies the bits back into the destination fixed type.
- Addition/subtraction are straightforward except saturating variants, which detect signed overflow or unsigned wrap and clamp to min/max encodable values.
- Multiplication/division choose between a simple wide-type path using `DINT_C_TYPE` and a manual multiword path that decomposes the operands into halves and reconstructs the product or quotient.
- Conversion code is heavily preprocessor-specialized: shifts align fractional bits, saturation clamps cross-mode results, and integer/float paths reinterpret widths according to mode metadata from the header.

## Dependencies
- Includes GCC target headers plus `fixed-bit.h`.
- Relies on mode-derived macros such as `FIXED_SIZE`, `FBITS`, `I_F_BITS`, `MODE_UNSIGNED`, `HAVE_PADDING_BITS`, `DINT_C_TYPE`, and conversion selectors.
- Uses `memcpy`; otherwise the implementation is mostly pure integer arithmetic.

## Integration points
- The build system compiles this source once per libgcc helper symbol using generated `-D` flags from make rules.
- GCC lowers fixed-point operations to these helper names when the target lacks direct instruction support.
- The same source also serves as the conversion backend between fixed-point modes and integer/floating types.

## Risks
- Correctness depends on many compile-time invariants from the header; a wrong mode description can produce subtly wrong arithmetic across every generated symbol for that mode.
- The manual multiword multiply/divide code is portable but intricate, especially around carries, sign correction, and padding-bit masking.
- Division-by-zero behavior is not explicitly guarded here and therefore follows target/runtime integer-division behavior.

## Test/build signals
- The source should be exercised through many build permutations rather than a single object build.
- Important runtime signals are saturation boundaries, signed/unsigned shift behavior, wide-mode multiplication/division, and conversions between modes with different fractional-bit counts.
- Link-time symbol coverage should match the generated object lists from `fixed-obj.mk` and `gen-fixed.sh`.

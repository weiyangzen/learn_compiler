# Research: sources/gcc/libgcc/floatunsitf.c

## Purpose
`floatunsitf.c` implements `__floatunsitf`, converting an unsigned single-word integer to TF-mode floating point, typically IEEE quad precision or another target `TFmode`.

## Important APIs/data structures
- Typedefs: `SItype`, `USItype`, and `TFtype`.
- Exported function: `TFtype __floatunsitf(USItype u)`.

## Control flow
- The function performs a signed cast and signed-to-`TFtype` conversion first.
- If the signed cast is negative, it adds back the missing top-bit contribution as `2^(word_bits)` in `TFtype`.
- Otherwise it returns the direct conversion result.

## Dependencies
- Uses only GCC mode typedefs and `__CHAR_BIT__`.
- Assumes the build environment supports `TFmode`.

## Integration points
- Provides the libgcc ABI helper for targets that lower unsigned-int to `TFmode` conversions through a runtime call.
- Shares the same correction strategy as `__floatunsidf` and `__floatunsixf`.

## Risks
- Correctness depends on the target’s `TFmode` semantics matching the mode typedef and on the signed intermediate behaving as expected.
- There is no dedicated rounding workaround here because the wider destination can represent all `USItype` values exactly.

## Test/build signals
- Basic build signal is successful export of `__floatunsitf`.
- Runtime coverage should include the maximum unsigned input and exactness checks across the full SI range.
- Missing `TFmode` support would fail at compile/configuration time rather than inside the function.

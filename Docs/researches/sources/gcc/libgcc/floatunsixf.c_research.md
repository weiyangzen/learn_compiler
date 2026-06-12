# Research: sources/gcc/libgcc/floatunsixf.c

## Purpose
`floatunsixf.c` implements `__floatunsixf`, the unsigned single-word integer to XF-mode floating conversion helper for targets that use `XFmode` extended precision.

## Important APIs/data structures
- Typedefs: `SItype`, `USItype`, and `XFtype`.
- Exported function: `XFtype __floatunsixf(USItype u)`.

## Control flow
- It converts through a signed intermediate exactly like the DF and TF variants.
- After casting to `SItype` and then `XFtype`, it checks whether the signed cast was negative.
- If so, it adds the top-bit contribution as a floating `2^(word_bits)` term; otherwise it returns the direct result.

## Dependencies
- Requires GCC support for `XFmode`.
- Uses only mode typedefs and integer-width assumptions.

## Integration points
- Serves compiler-generated conversions to extended precision on helper-based targets.
- The implementation is a minimal ABI shim rather than part of the larger `fp-bit.c` software FP engine.

## Risks
- As with sibling helpers, the implementation depends on two’s-complement-style interpretation of the signed intermediate.
- If `XFmode` is not truly wider than SI, the rationale for the simple correction path would weaken, but that would be a target configuration issue.

## Test/build signals
- Build validation is straightforward: the symbol should compile and link when `XFmode` exists.
- Runtime tests should focus on high-bit-set inputs and exactness for the entire SI range.
- Failures are most likely integration/configuration issues rather than logic errors in this small file.

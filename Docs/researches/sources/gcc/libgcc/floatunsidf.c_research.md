# Research: sources/gcc/libgcc/floatunsidf.c

## Purpose
`floatunsidf.c` implements `__floatunsidf`, the libgcc helper that converts an unsigned single-word integer to double precision when the target cannot do that conversion inline or directly in hardware.

## Important APIs/data structures
- Typedefs: `SItype`, `USItype`, and `DFtype`.
- Exported function: `DFtype __floatunsidf(USItype u)`.

## Control flow
- The function first casts the unsigned input to signed `SItype`, then converts that signed value to `DFtype`.
- If the signed cast is negative, it adds back `2^(word_bits)` as a floating value by doubling the top-bit constant.
- Otherwise the initial signed conversion result is already correct and is returned unchanged.

## Dependencies
- Uses GCC machine-mode typedef attributes only; there are no headers or libc calls.
- Relies on `__CHAR_BIT__` and ABI agreement that SI mode is the source width.

## Integration points
- Called by compiler-generated code for unsigned-int to double conversions on targets lacking a direct lowering.
- Shares the same algorithmic pattern as the TF/XF variants in sibling files.

## Risks
- The implementation assumes the signed conversion path is available and accurate, then patches only the high-bit case.
- Correctness depends on two’s-complement interpretation of the intermediate signed cast, which is standard libgcc practice but still ABI-sensitive.

## Test/build signals
- The file is trivial to compile and should export exactly `__floatunsidf`.
- Boundary tests around `0`, `INT_MAX`, `INT_MAX + 1`, and `UINT_MAX` are the main correctness signals.
- Linkage issues would show up as missing `__floatunsidf` for soft-float or helper-based targets.

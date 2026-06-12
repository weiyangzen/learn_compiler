# Research: sources/cmake/Utilities/cmliblzma/liblzma/rangecoder/range_common.h

## Purpose
Provides the shared constants, reset macros, and `probability` type used by both the range encoder and decoder implementations.

## Important APIs/data structures
- Constants:
  - `RC_SHIFT_BITS`
  - `RC_TOP_BITS`
  - `RC_TOP_VALUE`
  - `RC_BIT_MODEL_TOTAL_BITS`
  - `RC_BIT_MODEL_TOTAL`
  - `RC_MOVE_BITS`
- Reset macros:
  - `bit_reset(prob)`
  - `bittree_reset(probs, bit_levels)`
- Type alias: `typedef uint16_t probability;`

## Control flow
No runtime flow beyond the `bittree_reset` loop macro. The header mostly centralizes compile-time parameters for the arithmetic range coder and the shape of its adaptive probability model.

## Dependencies
- Includes `common.h` unless `BUILDING_PRICE_TABLEGEN` is set.

## Integration points
- Included by `range_decoder.h`, `range_encoder.h`, and indirectly by price-table generation.
- The chosen `probability` width constrains both the C logic and specialized x86-64 decoder assembly paths mentioned in comments.

## Risks
- These constants are foundational. Any change affects bitstream compatibility, table generation, parser price estimates, and assembly assumptions.
- The comments note that the 2024 branchless/assembly paths assume `probability` is `uint16_t`; changing the type would require coordinated low-level rewrites.

## Test/build signals
- Build signal: `BUILDING_PRICE_TABLEGEN` allows a stripped-down inclusion mode.
- Runtime-related signal: comments explicitly capture performance/security tradeoffs around probability width and initialization cost.

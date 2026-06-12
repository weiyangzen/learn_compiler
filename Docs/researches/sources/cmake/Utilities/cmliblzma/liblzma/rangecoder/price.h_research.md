# Research: sources/cmake/Utilities/cmliblzma/liblzma/rangecoder/price.h

## Purpose
Defines inline price-estimation helpers for range-coded bits and bit trees. These are used by the encoder’s optimal parser to compare alternatives without actually emitting them.

## Important APIs/data structures
- Constants:
  - `RC_MOVE_REDUCING_BITS`
  - `RC_BIT_PRICE_SHIFT_BITS`
  - `RC_PRICE_TABLE_SIZE`
  - `RC_INFINITY_PRICE`
- External table declaration: `lzma_rc_prices[RC_PRICE_TABLE_SIZE]`.
- Inline helpers:
  - `rc_bit_price()`
  - `rc_bit_0_price()`
  - `rc_bit_1_price()`
  - `rc_bittree_price()`
  - `rc_bittree_reverse_price()`
  - `rc_direct_price()`

## Control flow
There is no dynamic control flow beyond short loops inside the bittree helpers. Each function maps probabilities and symbol bits into additive “prices” using the precomputed `lzma_rc_prices` lookup table, matching the range coder’s cost model closely enough for parser decisions.

## Dependencies
- Depends on `probability` and `RC_BIT_MODEL_TOTAL` from `range_common.h`.
- The actual table contents are supplied by `price_table.c`.

## Integration points
- Included by `range_encoder.h` and used heavily by `lzma_encoder.c` and `lzma_encoder_optimum_normal.c`.
- Serves as the glue between current probability-model state and the optimal parser’s additive cost calculations.

## Risks
- Price quality depends on the generated table matching the encoder’s intended approximation. A mismatched table would hurt parser decisions without causing obvious crashes.
- These helpers are inline and pervasive; subtle arithmetic changes would ripple into compression ratio and potentially performance.

## Test/build signals
- Build signal: this header expects `lzma_rc_prices` to be defined exactly once elsewhere.
- Runtime-related signal: `RC_INFINITY_PRICE` is used as the sentinel for impossible/uninitialized DP states.

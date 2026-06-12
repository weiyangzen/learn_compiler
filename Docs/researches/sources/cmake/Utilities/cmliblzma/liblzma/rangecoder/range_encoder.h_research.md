# Research: sources/cmake/Utilities/cmliblzma/liblzma/rangecoder/range_encoder.h

## Purpose
Defines the range encoder used by LZMA compression, including symbol buffering, bit/direct/flush emission helpers, output draining, size simulation, and pending-byte accounting.

## Important APIs/data structures
- `lzma_range_encoder` with fields:
  - arithmetic state `low`, `cache_size`, `range`, `cache`
  - output counter `out_total`
  - pending symbol buffers `symbols[]`, `probs[]`, `count`, `pos`
- Symbol kinds: `RC_BIT_0`, `RC_BIT_1`, `RC_DIRECT_0`, `RC_DIRECT_1`, `RC_FLUSH`
- Inline APIs:
  - `rc_reset()`, `rc_forget()`
  - `rc_bit()`, `rc_bittree()`, `rc_bittree_reverse()`, `rc_direct()`, `rc_flush()`
  - `rc_shift_low()`, `rc_shift_low_dummy()`
  - `rc_encode()`, `rc_encode_dummy()`
  - `rc_pending()`

## Control flow
Callers append symbolic coding operations with `rc_bit()`, `rc_bittree()`, `rc_direct()`, and `rc_flush()`. `rc_encode()` later walks the buffered operations from `pos` to `count`, normalizes `range`, updates probability values for bit symbols, emits bytes via `rc_shift_low()`, and handles the special flush symbol by writing the final five bytes and resetting the encoder state.

`rc_encode_dummy()` replays the same pending operations against copied arithmetic state without mutating real probabilities or output buffers, letting higher layers test whether adding more symbols would exceed an output limit. `rc_pending()` reports how many bytes are still buffered conceptually.

## Dependencies
- Includes `range_common.h` and `price.h`.
- Uses `probability`, `RC_TOP_VALUE`, `RC_BIT_MODEL_TOTAL_BITS`, and related constants from the shared range-coder headers.

## Integration points
- Central dependency of `lzma_encoder.c`, which builds LZMA literals/matches into pending range-encoder symbols.
- `price_table.c` includes this header so the generated table is compiled in the same constant environment.

## Risks
- Pending-symbol buffering makes correctness dependent on synchronized use of `count`, `pos`, `rc_forget()`, and `rc_flush()`.
- `rc_encode_dummy()` must stay behaviorally aligned with `rc_encode()` or bounded-output mode will make wrong decisions.
- `RC_SYMBOLS_MAX` is derived from current LZMA emission needs; future symbol expansion in the encoder must revisit this bound.

## Test/build signals
- Build signal: header-only inline implementation means any compile target using the encoder gets a fully specialized version.
- Runtime signal: `rc_shift_low()` and `rc_encode()` return `true` when output space is exhausted, which is how higher layers implement resumable draining.
- Assertions protect assumptions such as maximum pending symbol count and non-partial state before `rc_forget()`.

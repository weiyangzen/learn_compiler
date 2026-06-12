# Research: sources/cmake/Utilities/cmliblzma/liblzma/rangecoder/range_decoder.h

## Purpose
Defines the range-decoder state type and the large macro toolkit used by the LZMA decoder to consume arithmetic-coded bits efficiently, including optional branchless C and x86-64 assembly specializations.

## Important APIs/data structures
- `lzma_range_decoder { uint32_t range, code, init_bytes_left; }`
- Initialization/reset helpers:
  - `rc_read_init()`
  - `rc_reset(range_decoder)`
  - `rc_is_finished(range_decoder)`
- Local-state macros:
  - `rc_to_local(...)`
  - `rc_is_fast_allowed()`
  - `rc_from_local(...)`
- Decoding primitives:
  - `rc_normalize`, `rc_normalize_safe`
  - `rc_if_0`, `rc_if_0_safe`
  - `rc_update_0`, `rc_update_1`
  - `rc_bit*`, `rc_bittree*`, `rc_direct*`, `rc_matched_literal`
- Configuration macro `LZMA_RANGE_DECODER_CONFIG` controlling basic, branchless, and asm variants.

## Control flow
The file implements nearly all hot-path range-decoder behavior as macros. Callers initialize with `rc_read_init()`, copy decoder state into locals using `rc_to_local()`, and then use the bit/bit-tree macros inside their own loops. “Safe” variants save a caller-defined sequence enum and jump out when input ends, enabling resumable decoding. Later sections conditionally redefine the basic macros with branchless C or inline assembly implementations depending on architecture and `LZMA_RANGE_DECODER_CONFIG`.

## Dependencies
- Includes `range_common.h`.
- Assumes caller scope contains variables like `in`, `in_size`, `symbol`, `coder`, and `goto out` targets when using many macros.

## Integration points
- Included directly by `lzma_decoder.c`, which supplies the surrounding state machine and sequence values expected by the safe macros.
- Also used by `price_tablegen.c` indirectly for shared constants, though not for the macro-heavy decode path.

## Risks
- This file is highly context-sensitive: many macros depend on caller locals and labels, so misuse outside the expected decoder pattern is easy.
- Multiple optimized variants redefine the same macro names. Any semantic mismatch between basic, branchless, and asm versions risks architecture-specific decode bugs.
- Performance-oriented inline assembly has detailed register/flag choreography; small edits can silently break correctness.

## Test/build signals
- Build signal: architecture and compiler detection choose defaults like `0x1F0` on x86-64 GCC/Clang.
- Runtime signal: `rc_read_init()` enforces the leading zero byte in range-coded streams and reports `LZMA_DATA_ERROR` if it is wrong.
- Comments capture benchmarking rationale for enabled variants, which is a useful maintenance signal when evaluating future tuning.

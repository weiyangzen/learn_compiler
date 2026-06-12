# Research: sources/cmake/Utilities/cmliblzma/liblzma/lzma/lzma_encoder.h

## Purpose
Declares the public and internal-facing LZMA encoder APIs for filter initialization, memory-usage estimation, property encoding, and raw LZMA backend creation/reset.

## Important APIs/data structures
- Forward declaration: `typedef struct lzma_lzma1_encoder_s lzma_lzma1_encoder;`
- Public-style entry points:
  - `lzma_lzma_encoder_init(...)`
  - `lzma_lzma_encoder_memusage(...)`
  - `lzma_lzma_props_encode(...)`
  - `lzma_lzma_lclppb_encode(...)`
- Conditional internal APIs behind `LZMA_LZ_ENCODER_H`:
  - `lzma_lzma_encoder_create(...)`
  - `lzma_lzma_encoder_reset(...)`
  - `lzma_lzma_encode(...)`

## Control flow
The header defines the expected encoder lifecycle: callers can validate/price memory, encode filter properties, create the raw encoder backend for LZMA1 or LZMA2, reset it with new options, and drive symbol emission through `lzma_lzma_encode()` if they are in the internal LZ layer.

## Dependencies
- Includes `common.h`.
- Uses liblzma types such as `lzma_next_coder`, `lzma_allocator`, `lzma_filter_info`, `lzma_options_lzma`, `lzma_lz_options`, `lzma_mf`, and `lzma_vli`.

## Integration points
- Consumed by the implementation in `lzma_encoder.c`, by LZMA2 code, and by higher-level raw encoder initialization code.
- The forward declaration allows other internals to store pointers to the encoder state without exposing the private struct layout.

## Risks
- Like the decoder header, inclusion order matters because several functions exist only when the lower-level LZ encoder interface macro is present.
- Callers must understand that `lzma_lzma_lclppb_encode()` uses inverted boolean error reporting (`false` on success, `true` on error).

## Test/build signals
- Build signal: conditional declarations separate public filter-facing use from internal raw-encoder use.
- Runtime-related signal: API partitioning encourages validation before allocation and explicit reset between chunks.

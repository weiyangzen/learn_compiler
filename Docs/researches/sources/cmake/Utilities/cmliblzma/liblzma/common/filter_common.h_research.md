# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/filter_common.h

## Purpose
Defines the small shared abstraction layer used by filter encoder and decoder registries to describe per-filter initialization and memory accounting.

## Important APIs/Data Structures
- `lzma_filter_coder`: common prefix for encoder-side and decoder-side registry entries, containing `id`, `init`, and `memusage`.
- `lzma_filter_find`: callback type used to resolve a filter ID to registry metadata.
- Declarations for `lzma_validate_chain()`, `lzma_raw_coder_init()`, and `lzma_raw_coder_memusage()`.

## Control Flow
There is no runtime logic in the header. Its main control-flow role is type unification: encoder and decoder registries intentionally begin with the same fields so they can be viewed through `lzma_filter_coder` and consumed by the common helpers in `filter_common.c`.

## Dependencies
Includes `common.h` and depends on liblzma’s shared types like `lzma_filter`, `lzma_next_coder`, `lzma_allocator`, and `lzma_vli`.

## Integration Points
This header is included by both `filter_encoder.c` and `filter_decoder.c`, making it the contract that keeps raw-chain assembly generic instead of duplicating logic per direction.

## Risks
The “common prefix” trick is intentionally layout-sensitive. Any future change that reorders fields in the encoder or decoder registry structs without updating this contract would produce invalid casts and very hard-to-debug behavior.

## Test/Build Signals
The file is minimal and build-oriented: if its declarations drift from the implementation, downstream compilation will fail quickly. Its small size is a signal that most behavior is intentionally centralized in `filter_common.c`.

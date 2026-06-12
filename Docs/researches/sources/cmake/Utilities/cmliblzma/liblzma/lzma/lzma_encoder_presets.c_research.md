# Research: sources/cmake/Utilities/cmliblzma/liblzma/lzma/lzma_encoder_presets.c

## Purpose
Provides the preset-to-option mapping for LZMA compression levels and the `EXTREME` modifier. This is the policy layer that translates a user-facing preset number into concrete `lzma_options_lzma` fields.

## Important APIs/data structures
- Single exported API: `lzma_lzma_preset(lzma_options_lzma *options, uint32_t preset)`.
- Uses standard option fields: `dict_size`, `lc`, `lp`, `pb`, `mode`, `mf`, `nice_len`, `depth`, and preset dictionary fields.

## Control flow
The function splits the input into `level` and `flags`, validates that the level is `0..9` and that only `LZMA_PRESET_EXTREME` is present, then initializes a baseline option set. It assigns dictionary size from a small power-of-two table, chooses fast mode with HC3/HC4 for levels `0..3`, normal mode with BT4 for higher levels, and adjusts `nice_len`/`depth` according to the selected level. If `EXTREME` is set, it forces normal mode and overrides `nice_len`/`depth` to more exhaustive settings.

## Dependencies
- Includes only `common.h`.
- Depends on preset-related constants and `lzma_options_lzma` field definitions from liblzma common headers.

## Integration points
- Used by higher-level API code that supports `lzma_preset()` style configuration.
- Downstream encoder setup consumes the populated `lzma_options_lzma` without needing to understand preset policy.

## Risks
- Preset policy is table-driven and compact; changing one field for one level can have broad compatibility or performance implications.
- The function returns `true` on error and `false` on success, which is easy to misuse.
- `xz` relies on this file even in decode-only configurations, so build assumptions around encoder-only code must not leak here.

## Test/build signals
- Build signal: file comment explicitly notes it is needed even when only decoding is enabled.
- Runtime signal: invalid levels or unsupported flags produce a boolean error immediately; otherwise callers get a fully populated option structure.

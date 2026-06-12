# Research: sources/cmake/Utilities/cmliblzma/liblzma/lz/lz_decoder.h

## Purpose
Defines the shared dictionary abstraction and decoder vtable used by liblzma’s LZ-style decoders.

## Important APIs/Data Structures
- `lzma_dict`: dictionary buffer metadata, write positions, wrap/reset flags, and fullness accounting.
- `lzma_lz_options`: dictionary-size and preset-dictionary parameters returned by LZ-specific decoder initializers.
- `lzma_lz_decoder`: function table for decode, reset, uncompressed-size configuration, and teardown.
- `lzma_lz_decoder_init()` / `lzma_lz_decoder_memusage()`: wrapper initialization and sizing declarations.
- Inline helpers such as `dict_get`, `dict_repeat`, `dict_put`, `dict_write`, and `dict_reset`.

## Control Flow
The header’s executable logic lives in inline dictionary helpers. They implement byte lookup, match-distance validation, repeated-sequence copying with overlap handling, direct byte insertion, bulk writes, and deferred reset signaling.

## Dependencies
Includes `common.h` for liblzma base types, constants, and utility macros. The inline helpers depend on `memcpy`, `lzma_bufcpy`, and shared macros like `my_min`.

## Integration Points
Included by `lz_decoder.c` and LZ-based decoder implementations such as LZMA2. The inline helpers are the common vocabulary that decoder backends use to materialize literals and matches into the history window.

## Risks
The dictionary layout is intentionally nontrivial because it reserves `2 * LZ_DICT_REPEAT_MAX` extra bytes to simplify repeat copies. Any misuse of `full`, `pos`, or `has_wrapped` can silently allow invalid back-references or corrupt replay semantics.

## Test/Build Signals
The strongest signals are decoder tests that hit long repeats, overlap cases, preset dictionaries, and dictionary resets. Because much logic is inline, compile-time inclusion across multiple decoder units also matters.

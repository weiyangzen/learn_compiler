# Research: sources/cmake/Utilities/cmliblzma/liblzma/lz/lz_decoder.c

## Purpose
Implements the shared LZ output-window layer used by LZ77-style decoders in liblzma. It manages the dictionary buffer, handles preset dictionaries and wraparound, and optionally bridges another filter in front of the actual LZ-based decoder.

## Important APIs/Data Structures
- `lzma_coder`: owns `lzma_dict`, the actual LZ decoder vtable (`lzma_lz_decoder`), optional chained `lzma_next_coder`, completion flags, and a temporary buffer for chained mode.
- `lzma_lz_decoder_init()`: exported initializer that allocates the dictionary and binds a specific LZ-based decoder implementation.
- `lzma_lz_decoder_memusage()`: size estimator for the wrapper layer.
- `decode_buffer()`: core loop that lets the LZ-specific decoder fill the dictionary and copies completed bytes to the caller’s output.

## Control Flow
`lz_decode()` has two modes. If there is no next filter, it decodes directly from input to the dictionary via `decode_buffer()`. If another filter precedes the LZ decoder, it first asks that filter to produce bytes into `temp.buffer`, then feeds that buffer into `decode_buffer()` until either output fills, the inner LZ decoder finishes, or the upstream filter ends. `lz_decoder_reset()` and `dict_reset()` interactions preserve dictionary invariants across resets.

## Dependencies
Depends on `lz_decoder.h` for dictionary helpers and decoder vtable definitions. Uses shared `lzma_next_*` filter-chain helpers, allocator helpers, and the concrete LZ-based decoder implementation passed in through `lz_init`.

## Integration Points
This is the generic shell behind specific decoders like LZMA2. It sits inside raw-decoder initialization, allocates the history window for the underlying decoder, and can host a preceding filter if future formats need that arrangement.

## Risks
Dictionary wraparound and the extra `LZ_DICT_REPEAT_MAX` padding are correctness-critical. The code deliberately rounds tiny dictionaries up to 4096 bytes, which can hide corruption cases involving too-small true dictionary sizes. Chained decoding has tricky end-of-stream rules when the upstream filter ends before the LZ payload is logically complete.

## Test/Build Signals
Assertions document assumptions around copy sizes and dictionary positions. Good signals include preset-dictionary tests, wraparound tests, reset-path tests, and any decoder that exercises chained mode rather than direct input.

# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/auto_decoder.c

## Purpose
Implements format autodetection across `.xz`, `.lzma` (LZMA_Alone), and optionally `.lz` (lzip) inputs.

## Important APIs/Data Structures
- `lzma_auto_coder` stores the chosen nested decoder, memlimit, decoder flags, and state.
- `lzma_auto_decoder(...)` is the public stream setup API.
- `auto_decoder_get_check(...)` and `auto_decoder_memconfig(...)` forward metadata queries to the active nested decoder.

## Control Flow
On the first input byte, `auto_decode` chooses a backend: `0xFD` means `.xz`, `0x4C` means lzip when enabled, otherwise it initializes the picky `.lzma` decoder. After selection it delegates to the nested decoder. If concatenated mode is enabled and a `.lzma` stream ends, the wrapper enters a finish state that rejects trailing garbage and waits for `LZMA_FINISH`.

## Dependencies
Depends on `stream_decoder.h`, `alone_decoder.h`, and optionally `lzip_decoder.h`.

## Integration Points
This is the high-level convenience decoder for applications that do not know the incoming container format ahead of time.

## Risks
Format detection is intentionally heuristic and relies on byte patterns that are valid because of format-specific constraints. The concatenated-mode tail handling is also subtle because `.lzma` lacks native concatenation semantics.

## Test/Build Signals
Feature availability changes with `HAVE_LZIP_DECODER`. Supported flags are validated against `LZMA_SUPPORTED_FLAGS`, and `.lzma` check-reporting signals are synthesized manually because that nested decoder lacks flag handling.

# Research: sources/cmake/Utilities/cmcurl/lib/curlx/base64.c

## Purpose
- Provides internal Base64 and Base64URL encode/decode helpers used by authentication and protocol code that needs portable binary-text conversion.

## Important APIs/Data Structures
- Public functions are `curlx_base64_encode`, `curlx_base64url_encode`, and `curlx_base64_decode`.
- Exposes the standard encoding table through `curlx_base64encdec`; internally keeps a URL-safe alphabet and a compact decode table.
- Internal helper `base64_encode(...)` parameterizes the alphabet and padding behavior.

## Control Flow
- Decode flow validates input length and padding first, precomputes decoded size, builds a 256-byte lookup table, decodes full 4-character quantums, then handles the padded tail separately.
- Encode flow rejects oversized input, allocates the exact output size, emits full 3-byte groups, then handles 1-byte or 2-byte tails with optional padding.
- All success paths return allocated NUL-terminated buffers plus explicit lengths; all failure paths return a `CURLcode` and free transient allocations.

## Dependencies
- Depends on `curl_setup.h` and `curlx/base64.h`.
- Uses the allocator macros from `curl_setup.h`.

## Integration Points
- Shared utility layer for any cmcurl code that needs RFC 4648-style encoding without depending on external libraries.
- The URL-safe encoder differs only in alphabet and omitted padding, which makes the helper reusable across token/signature use cases.

## Risks
- Decoder is strict about input length and padding placement; callers cannot rely on permissive parsing.
- Size checks prevent runaway allocation, but callers still own freeing the returned buffers.

## Test/Build Signals
- Comment references `@unittest: 1302` for both encode and decode paths.
- `DEBUGASSERT` checks the maximum input-size contract during encoding.


# Research: sources/cmake/Utilities/cmliblzma/liblzma/api/lzma/vli.h

## Purpose
This header defines liblzma’s variable-length integer abstraction for `.xz` metadata fields. It standardizes the 63-bit little-endian base-128 encoding used throughout headers and indexes.

## Important APIs/data structures
Important constants are `LZMA_VLI_MAX`, `LZMA_VLI_UNKNOWN`, `LZMA_VLI_BYTES_MAX`, and `LZMA_VLI_C(n)`. The type is `lzma_vli` (`uint64_t` today). Core APIs are `lzma_vli_encode`, `lzma_vli_decode`, `lzma_vli_size`, and validation macro `lzma_vli_is_valid`.

## Control flow
Both encode and decode support single-call and multi-call modes. In single-call mode the caller passes `NULL` for `vli_pos`; multi-call mode tracks partial progress in `*vli_pos` and returns `LZMA_OK` until the operation completes with `LZMA_STREAM_END`. This lets streaming parsers and serializers work with bounded buffers.

## Dependencies
The file depends on `lzma_ret` and integer primitives from the common public API scaffolding.

## Integration points
`block.h`, `stream_flags.h`, `index.h`, `index_hash.h`, and filter/property serialization all rely on VLI semantics for on-disk sizing and parsing. `LZMA_VLI_UNKNOWN` is also reused as a sentinel in many structs and filter arrays.

## Risks
There are two subtle correctness boundaries: values must fit the 63-bit representable range unless using the special unknown sentinel, and encodings must be minimal. The API deliberately distinguishes truncated input/output exhaustion from malformed encodings via different return codes depending on call mode.

## Test/build signals
Tests should cover all 1-9 byte encodings, minimal-encoding rejection, boundary values, and partial-progress behavior in multi-call mode. Because this format underpins many other headers, even small regressions propagate widely.

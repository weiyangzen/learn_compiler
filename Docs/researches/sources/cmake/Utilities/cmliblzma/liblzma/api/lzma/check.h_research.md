# Research: sources/cmake/Utilities/cmliblzma/liblzma/api/lzma/check.h

## Purpose
This header exposes the public integrity-check API used by liblzma streams and blocks. It defines supported Check IDs, sizing helpers, direct CRC functions, and a way to query the check type discovered by a decoder.

## Important APIs/data structures
The central enum is `lzma_check` with `LZMA_CHECK_NONE`, `LZMA_CHECK_CRC32`, `LZMA_CHECK_CRC64`, and `LZMA_CHECK_SHA256`. Important constants are `LZMA_CHECK_ID_MAX` and `LZMA_CHECK_SIZE_MAX`. Exported functions are `lzma_check_is_supported`, `lzma_check_size`, `lzma_crc32`, `lzma_crc64`, and `lzma_get_check`.

## Control flow
Most functions are pure queries. `lzma_check_is_supported` and `lzma_check_size` let callers validate/check capability before use. During decode, the relevant runtime flow is: initialize a decoder through `container.h`, call `lzma_code`, react to `LZMA_NO_CHECK`, `LZMA_UNSUPPORTED_CHECK`, or `LZMA_GET_CHECK`, and only then call `lzma_get_check`.

## Dependencies
It depends on shared types from `base.h` and integer types from the umbrella include path. Runtime implementation is provided by `liblzma/check/check.c`.

## Integration points
`stream_flags.h`, `block.h`, `container.h`, and `index.h` all use `lzma_check` values. The direct CRC entry points also support internal checksum maintenance and any application-level validation outside container decoding.

## Risks
The main API hazard is `lzma_get_check`: the header explicitly says calling it outside the narrow post-`lzma_code` states is undefined behavior. Another subtlety is that unsupported future Check IDs may still have defined sizes, so support and size queries answer different questions.

## Test/build signals
Tests should cover all documented size values, out-of-range behavior, and warning-state handling around `lzma_get_check`. Build-time feature variation matters because support can differ by liblzma configuration even though the enum values are stable.

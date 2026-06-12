# Research: sources/cmake/Source/kwsys/Base64.c

## Purpose
`Base64.c` provides the C implementation of KWSys base64 encoding and decoding. It exposes low-level routines for encoding complete and partial byte triplets and for decoding padded base64 quartets back into binary data.

## Important APIs/Data Structures
- `kwsysBase64EncodeTable[65]`: alphabet used for output encoding.
- `kwsysBase64DecodeTable[256]`: precomputed byte-to-value lookup table with `0xFF` sentinels for invalid characters.
- `kwsysBase64_Encode3`, `kwsysBase64_Encode2`, `kwsysBase64_Encode1`: fixed-size helpers for 3-, 2-, and 1-byte chunks.
- `kwsysBase64_Encode(...)`: stream-style encoder over an input buffer with optional explicit end marking.
- `kwsysBase64_Decode3(...)`: decodes one 4-character base64 group into up to 3 bytes and returns decoded byte count.
- `kwsysBase64_Decode(...)`: buffer decoder that can stop based on expected output length or max encoded input length.

## Control Flow
- Encoding:
- iterate over full 3-byte blocks and emit 4 encoded characters each;
- handle a trailing 2-byte or 1-byte fragment with `=` padding;
- optionally emit a terminating invalid block of `====` when `mark_end` is requested and input length is a multiple of 3.
- Decoding:
- translate each quartet through the decode table;
- reject the quartet if any translated byte is `0xFF`;
- reconstruct 1, 2, or 3 output bytes depending on `=` padding;
- in full-buffer mode, stop when the requested output space is filled;
- in bounded-input mode, stop when a short decoded group or the max input range is reached.

## Dependencies
- `kwsysPrivate.h` and the generated `Base64.h` header for namespace/config setup.
- Pure C runtime only; no heap allocation or I/O dependencies.

## Integration Points
- Intended as a reusable C utility inside KWSys and parent projects embedding KWSys.
- Suitable for callers that already manage input/output buffers and need deterministic encoding without C++ dependencies.
- The generated header path indicates it participates in KWSys’ configurable namespace/export system.

## Risks
- The API assumes callers size output buffers correctly; there is no internal bounds checking beyond the provided lengths.
- `kwsysBase64_Decode3` treats any invalid decode-table entry as failure, so malformed input handling is coarse.
- The `mark_end` convention is specialized behavior that callers must understand; using `====` as a sentinel is nonstandard if a consumer expects plain RFC-style output only.

## Test/Build Signals
- The implementation is deterministic and isolated, making unit tests for round-trips, padding cases, invalid input, and `mark_end` behavior the key signal.
- Build coverage is lightweight because the file is plain C with no platform branches.
- Its inclusion in KWSys means header generation and namespace macro configuration must remain valid for the functions to compile and link.

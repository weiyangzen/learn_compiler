# Research: sources/cmake/Utilities/cmlibrhash/librhash/hex.h

## Purpose
Declares librhash’s digest/text formatting helpers for hex, base32, base64, URL encoding, and integer printing.

## Important APIs/data structures
- Function declarations:
  - `rhash_byte_to_hex(...)`
  - `rhash_byte_to_base32(...)`
  - `rhash_byte_to_base64(...)`
  - `rhash_print_hex_byte(...)`
  - `rhash_urlencode(...)`
  - `rhash_base64_url_encoded_helper(...)`
  - `rhash_sprintI64(...)`
- Length macros:
  - `BASE32_LENGTH(bytes)`
  - `BASE64_LENGTH(bytes)`

## Control flow
No implementation logic here. The header establishes the textual formatting surface used by the wider librhash API.

## Dependencies
- Includes `ustd.h`.

## Integration points
- Implemented by `hex.c`.
- Consumed by higher-level digest-string formatting code elsewhere in librhash.

## Risks
- The declaration for `rhash_print_hex_byte()` is notable because its implementation is not in this subset; callers depend on broader librhash coverage beyond the listed files.

## Test/build signals
- Build signal: C++ linkage guards are present.
- Runtime-related signal: length macros provide deterministic sizing for callers before writing output.

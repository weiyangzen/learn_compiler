# Research: sources/cmake/Utilities/cmlibrhash/librhash/hex.c

## Purpose
Implements textual encoding helpers for librhash: hexadecimal, base32, base64, URL encoding, and decimal formatting of 64-bit integers.

## Important APIs/data structures
- Exported functions:
  - `rhash_byte_to_hex(...)`
  - `rhash_byte_to_base32(...)`
  - `rhash_byte_to_base64(...)`
  - `rhash_base64_url_encoded_helper(...)`
  - `rhash_urlencode(...)`
  - `rhash_sprintI64(...)`
- Static lookup data: `url_safe_char_mask[4]`.
- Macro `IS_URL_GOOD_CHAR(c)`.

## Control flow
Each encoder walks its source buffer and emits text directly into the destination buffer. Hex is straightforward nibble mapping. Base32 and base64 maintain a rolling `shift` state to assemble output symbols from arbitrary byte boundaries. `rhash_base64_url_encoded_helper()` processes large inputs in chunks, optionally percent-encoding the base64 text afterward. `rhash_urlencode()` supports a sizing-only mode when `dst == NULL`. `rhash_sprintI64()` either counts decimal digits or writes them backward into a local scratch buffer before copying out.

## Dependencies
- Includes `hex.h`, `util.h`, `<ctype.h>`, and `<string.h>`.
- Uses `BASE64_LENGTH()` from the header and `RHASH_ASSERT` from utilities.

## Integration points
- Used by higher-level librhash formatting code to render digests and magnet-link components.
- Works alongside `algorithms.h` metadata flags like base32/default-output hints.

## Risks
- Callers are responsible for providing sufficiently large output buffers; these helpers do not allocate memory.
- URL-encoding behavior is RFC 3986 oriented; changes would affect externally visible digest-string formats.
- Base32/base64 code is compact and manual, so off-by-one or padding regressions would be easy to introduce.

## Test/build signals
- Build signal: no external dependencies beyond the bundled utility layer and standard C headers.
- Runtime signal: several functions support “measure only” behavior (`dst == NULL`), which is an implicit API contract higher layers likely rely on.

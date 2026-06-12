# Research: sources/cmake/Source/cmUuid.cxx

## Purpose
Implements namespace-based UUID generation and parsing utilities according to RFC 4122 conventions using MD5 or SHA-1 digests.

## Important APIs/Data Structures
Implements `FromMd5`, `FromSha1`, `StringToBinary`, and helper routines `CreateHashInput`, `FromDigest`, `BinaryToString`, `ByteToHex`, `StringToBinaryImpl`, and `IntFromHexDigit`. The local `kUuidGroups` array encodes the `8-4-4-4-12` UUID textual grouping as byte counts.

## Control Flow
Generation concatenates the namespace bytes with the input name, hashes the buffer, then overwrites version and variant bits in the first 16 digest bytes before formatting to text. Parsing validates the 36-character dashed form, decodes each hex pair, and rejects malformed group boundaries or digits.

## Dependencies
Depends on `cmCryptoHash` for digest computation and standard containers/memory utilities for byte handling.

## Integration Points
This utility is a reusable source of stable name-based UUIDs for subsystems that need deterministic identifiers rather than random UUIDs. Parsing support lets callers round-trip textual UUIDs into binary namespace seeds.

## Risks
The implementation assumes the input namespace is already the correct 16-byte binary UUID. It also truncates SHA-1 to 16 bytes, which is standard for UUIDv5 but important for callers expecting full digest exposure. Any misuse of non-owning string views or malformed namespace lengths is left to the caller.

## Test/Build Signals
The code is algorithmic and deterministic, making it well suited to unit tests against known RFC examples. Successful build requires `cmCryptoHash` support for both MD5 and SHA-1 algorithms.

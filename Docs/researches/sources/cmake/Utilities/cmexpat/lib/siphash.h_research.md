# Research: sources/cmake/Utilities/cmexpat/lib/siphash.h

## Purpose
This single-header implementation supplies SipHash-2-4 for Expat's internal hashing and hash-salt hardening. It gives the parser a compact, embeddable keyed hash function suitable for defending internal hash tables against collision-based denial-of-service inputs.

## Important APIs/data structures
- Core structs:
  - `struct sipkey` with `k[2]`
  - `struct siphash` with state words `v0..v3`, an 8-byte buffer, pointer `p`, and processed-byte count `c`
- Key conversion and hashing entry points:
  - `sip_tokey`
  - `sip24_init`
  - `sip24_update`
  - `sip24_final`
  - `siphash24`
- Optional helpers:
  - `sip_tobin` and `sip_binof` when `SIPHASH_TOBIN` is enabled
  - `sip24_valid` self-test vectors
  - standalone `main` when `SIPHASH_MAIN` is defined
- Important macros:
  - `SIP_ULL`
  - `SIP_ROTL`
  - `SIP_U32TO8_LE`, `SIP_U64TO8_LE`, `SIP_U8TO64_LE`
  - `SIPHASH_INITIALIZER`
  - `SIP_KEYLEN`

## Control flow
- `sip_tokey` converts 16 raw key bytes into two little-endian 64-bit words.
- `sip24_init` seeds the four SipHash state words by XORing the key with fixed initialization constants.
- `sip24_update` buffers input until 8 bytes are available, then folds each block through two SipHash rounds.
- `sip24_final` constructs the final length-tagged block from any tail bytes, applies two compression rounds, flips the finalization constant, then applies four more rounds and XOR-reduces the state.
- `siphash24` is the convenience one-shot wrapper around init, update, and final.
- `sip24_valid` iterates through 64 known-answer test vectors and returns pass/fail.

## Dependencies
- Includes `<stddef.h>` and `<cm3p/kwiml/int.h>`.
- Uses KWIML integer typedef fallbacks if standard-width integer macros are unavailable.
- No separate source file is required; all functions are `static` in the header.

## Integration points
- Expat can use this implementation anywhere it needs keyed hashing of parser-internal strings or names, particularly when public APIs such as `XML_SetHashSalt` control salting behavior.
- The self-test path (`SIPHASH_MAIN`) lets maintainers validate the implementation in isolation.
- KWIML integration matches CMake's vendored portability layer rather than relying on `<stdint.h>` directly.

## Risks
- Header-only `static` functions duplicate code in every translation unit that includes it; intended inclusion scope should stay narrow.
- Endianness handling is explicit and little-endian by construction inside the algorithm helpers; refactors must preserve exact byte ordering.
- Security value depends on correct key generation and integration elsewhere; the hash itself is only one part of the hardening story.

## Test/build signals
- Build signal: successful compilation requires the KWIML integer header and compatible C89-style code paths.
- Functional signal: `sip24_valid` provides built-in known-answer coverage and is the strongest local verification signal in this file set.
- Security signal: parser tests that vary hash salt or defend against collision-heavy inputs indirectly rely on this implementation.

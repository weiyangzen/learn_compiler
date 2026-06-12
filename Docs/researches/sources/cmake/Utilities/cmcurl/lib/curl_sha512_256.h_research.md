# Research: sources/cmake/Utilities/cmcurl/lib/curl_sha512_256.h

## Purpose
- Declares the SHA-512/256 contract used by libcurl digest-auth code and its generic HMAC wrapper.

## Important APIs/Data Structures
- Defines `CURL_HAVE_SHA512_256` when the feature is available.
- Declares `Curl_HMAC_SHA512_256[1]` as the exported HMAC descriptor.
- Declares `Curl_sha512_256it(...)` and defines `CURL_SHA512_256_DIGEST_LENGTH` as `32`.

## Control Flow
- Entire header is compiled only when both digest auth and SHA-512/256 support are enabled.
- No runtime logic appears here; it is a pure API declaration surface.

## Dependencies
- Includes `curl_setup.h` and `curl_hmac.h`.

## Integration Points
- Consumers can depend on the fixed digest length and HMAC parameter table without knowing which backend implementation was selected in the `.c` file.
- Pairs directly with `curl_sha512_256.c`; the header is intentionally narrow so backend selection stays private.

## Risks
- Feature gating can make the API disappear in some builds; any includer must mirror the same preprocessor assumptions.
- Header/implementation mismatch around digest length or exported symbol shape would break generic HMAC consumers.

## Test/Build Signals
- Build coverage across digest-auth enabled/disabled configurations is the main signal.
- No standalone tests are referenced in the header.


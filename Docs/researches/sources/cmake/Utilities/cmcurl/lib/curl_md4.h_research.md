# Research: sources/cmake/Utilities/cmcurl/lib/curl_md4.h
## Purpose
Declares the MD4 one-shot helper used primarily by curl's NTLM implementation. It keeps MD4 exposure tightly scoped to builds that actually need NTLM core support.

## Important APIs/Data Structures
When `USE_CURL_NTLM_CORE` is enabled, the header defines `MD4_DIGEST_LENGTH` and declares `Curl_md4it(unsigned char *output, const unsigned char *input, const size_t len)`. No structs are introduced.

## Control Flow
The header itself is declarative. Callers supply input bytes and an output buffer and expect the implementation to compute a one-shot MD4 digest.

## Dependencies
It includes `curl_setup.h` and is gated entirely by `USE_CURL_NTLM_CORE`. That makes MD4 unavailable in builds without NTLM core.

## Integration Points
`curl_ntlm_core.c` uses this API to build NT password hashes. The narrow one-shot surface keeps other code from depending on an incremental MD4 interface.

## Risks
MD4 is legacy cryptography, so keeping it tightly feature-gated is appropriate. The simple API also assumes the caller supplies a sufficiently sized output buffer.

## Test/Build Signals
`USE_CURL_NTLM_CORE` is the decisive build signal. NTLM regression tests implicitly validate this header through `Curl_ntlm_core_mk_nt_hash()`.

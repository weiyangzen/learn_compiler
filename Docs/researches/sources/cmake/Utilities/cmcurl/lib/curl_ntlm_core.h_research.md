# Research: sources/cmake/Utilities/cmcurl/lib/curl_ntlm_core.h
## Purpose
Declares the low-level NTLM crypto helpers used by curl's authentication layer. It separates message framing from the hash/response generation primitives.

## Important APIs/Data Structures
When `USE_CURL_NTLM_CORE` is enabled, the header forward-declares `struct ntlmdata`, defines little-endian byte-emission macros `SHORTPAIR` and `LONGQUARTET`, and declares all LM/NT/NTLMv2 response-building helpers. The SSPI-independent routines are further gated away when `USE_WINDOWS_SSPI` is active.

## Control Flow
There is no runtime implementation in the header, but it codifies compile-time selection between generic NTLM core and Windows SSPI-backed builds. Callers choose the appropriate response helper based on which phase of NTLM negotiation they are building.

## Dependencies
It includes `curl_setup.h` and relies on `struct ntlmdata` being defined elsewhere in the auth layer. The API surface also assumes curl crypto helpers declared in neighboring headers are present in compatible builds.

## Integration Points
Higher-level authentication code can include this header to produce type-3 message fields without embedding backend-specific crypto details. The byte-pair macros are also integration conveniences for serializing little-endian values into protocol buffers.

## Risks
The API is tightly tied to legacy NTLM semantics, so incorrect use can easily produce wire-compatible but insecure or invalid responses. The conditional exposure of NTLMv2 helpers in non-SSPI builds also means portable callers must respect build flags carefully.

## Test/Build Signals
`USE_CURL_NTLM_CORE` and `USE_WINDOWS_SSPI` are the dominant build signals. Tests should validate exact byte outputs of the declared helpers because this API is consumed by wire-format message builders.

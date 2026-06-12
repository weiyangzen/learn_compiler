# Research: sources/cmake/Utilities/cmcurl/lib/smb.h

## Purpose
This header is the minimal declaration surface for the SMB protocol handler. It allows the rest of cmcurl to reference the SMB protocol descriptor without importing protocol implementation details.

## Important APIs/data structures
- `extern const struct Curl_protocol Curl_protocol_smb` when both `CURL_ENABLE_SMB` and `USE_CURL_NTLM_CORE` are enabled.

## Control flow
The file is entirely compile-time gated. In supported builds it exposes the protocol vtable symbol; otherwise it exposes nothing, preventing unsupported builds from linking SMB accidentally.

## Dependencies
- `struct Curl_protocol`
- Feature flags `CURL_ENABLE_SMB` and `USE_CURL_NTLM_CORE`

## Integration points
- Protocol registration or URL dispatch code can include this header to bind SMB support conditionally.
- `smb.c` provides the implementation.

## Risks
- Because the declaration disappears entirely when SMB support is disabled, calling code must respect the same feature gates.
- Header and implementation must stay synchronized on the exact exported symbol name.

## Test/build signals
- Strong build signal: the dual feature guard must match the implementation file’s guard.
- A supported build should link `Curl_protocol_smb`; unsupported builds should compile cleanly without any SMB references.

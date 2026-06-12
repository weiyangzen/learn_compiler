# Research: sources/cmake/Utilities/cmcurl/lib/curl_ntlm_core.c
## Purpose
Implements the cryptographic core of curl's NTLM and NTLMv2 authentication support. It builds LM/NT hashes, DES-based responses, HMAC-MD5-based NTLMv2 values, and Windows FILETIME timestamps used in type-3 messages.

## Important APIs/Data Structures
Exported functions are `Curl_ntlm_core_lm_resp()`, `Curl_ntlm_core_mk_lm_hash()`, `Curl_ntlm_core_mk_nt_hash()`, `Curl_ntlm_core_mk_ntlmv2_hash()`, `Curl_ntlm_core_mk_ntlmv2_resp()`, and `Curl_ntlm_core_mk_lmv2_resp()`. Important internals include DES key-expansion helpers, optional `curl_des_set_odd_parity()`, `struct ms_filetime`, and Unicode conversion helpers.

## Control Flow
Compile-time crypto backend selection happens first, choosing OpenSSL, wolfSSL, GnuTLS/nettle, mbedTLS, OS/400 crypto, or Win32 crypto paths. Runtime hash generation then follows NTLM recipe steps: uppercase/password truncation for LM, UTF-16LE conversion plus MD4 for NT, HMAC-MD5 over identity for NTLMv2 hash, and construction of the NTLMv2 response blob with timestamp, nonce, target info, and server challenge.

## Dependencies
The file depends on `curl_ntlm_core.h`, `curl_md4.h`, `curl_md5.h`, `curl_hmac.h`, `strcase.h`, `urldata.h`, and `vauth/vauth.h`. External crypto dependencies vary by backend and include DES implementations from multiple libraries.

## Integration Points
Higher-level NTLM message builders in curl's auth layer call these routines when assembling type-1/type-2/type-3 exchanges. The file is intentionally the low-level crypto engine beneath protocol-specific framing code.

## Risks
This module contains legacy authentication algorithms and many backend branches, so subtle backend inconsistency can break interoperability. The FILETIME and Unicode-conversion code also has portability-sensitive arithmetic and size assumptions. Debug-only `CURL_FORCETIME` affects timestamp generation, which is helpful for reproducible tests but changes security material deterministically.

## Test/Build Signals
`USE_CURL_NTLM_CORE` gates the whole file, and individual crypto backend macros choose materially different implementations. The source comments reference unit test `1600` for NT hash generation, and `CURL_FORCETIME` is an explicit determinism hook for NTLMv2 response tests.

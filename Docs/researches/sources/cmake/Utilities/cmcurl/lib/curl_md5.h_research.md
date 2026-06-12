# Research: sources/cmake/Utilities/cmcurl/lib/curl_md5.h
## Purpose
Defines curl's MD5 abstraction and one-shot helper for consumers such as NTLM and digest authentication. It allows MD5 backends to be selected behind a stable curl interface.

## Important APIs/Data Structures
The header declares callback typedefs `Curl_MD5_init_func`, `Curl_MD5_update_func`, and `Curl_MD5_final_func`, plus `struct MD5_params` and `struct MD5_context`. It exports `Curl_DIGEST_MD5`, `Curl_HMAC_MD5`, the one-shot `Curl_md5it()`, and streaming helpers `Curl_MD5_init()`, `Curl_MD5_update()`, and `Curl_MD5_final()`.

## Control Flow
Callers can either hash in one shot or allocate a streaming `MD5_context` based on a selected `MD5_params` table. The pairing with `Curl_HMAC_MD5` also allows MD5 to participate in the generic HMAC layer.

## Dependencies
The header is enabled when NTLM core without Windows SSPI or digest auth support is present, and it includes `curl_hmac.h`. It therefore sits at the intersection of plain hash and keyed-hash support.

## Integration Points
`curl_ntlm_core.c` uses the MD5/HMAC surfaces for NTLMv2 responses, while digest auth code elsewhere uses the same abstractions. Exporting both `Curl_DIGEST_MD5` and `Curl_HMAC_MD5` lets callers share the same underlying backend.

## Risks
MD5 is legacy cryptography, so the interface exists for compatibility-sensitive protocols rather than modern security design. Any mismatch between `md5_resultlen` and caller expectations would immediately break authentication message generation.

## Test/Build Signals
The feature guard is the main build signal. Good tests cover both one-shot and incremental hashing, plus HMAC interoperability through `Curl_HMAC_MD5`.

# Research: sources/cmake/Utilities/cmcurl/lib/curl_hmac.h
## Purpose
Defines curl's generic HMAC abstraction so protocol code can compute keyed hashes through pluggable underlying digest implementations. It is a reusable crypto interface used by NTLM, AWS signing, digest auth, SSH, and SSL-adjacent code.

## Important APIs/Data Structures
The header defines callback typedefs `HMAC_hinit`, `HMAC_hupdate`, and `HMAC_hfinal`, plus `struct HMAC_params` and `struct HMAC_context`. Exported functions are `Curl_HMAC_init()`, `Curl_HMAC_update()`, `Curl_HMAC_final()`, and one-shot `Curl_hmacit()`.

## Control Flow
The abstraction expects callers either to allocate an HMAC context and stream updates through it or to use the one-shot helper. Runtime selection of concrete hash logic happens through the `HMAC_params` table supplied by the caller.

## Dependencies
The header is feature-gated and only active when at least one consumer category is enabled, including NTLM core, AWS, digest auth, libssh2, or SSL. It relies on `CURLcode` and curl setup definitions from surrounding includes.

## Integration Points
Other files in this subset rely on it indirectly, especially `curl_md5.h` and `curl_ntlm_core.c`. The design lets curl share one keyed-hash interface across multiple crypto backends and protocol implementations.

## Risks
Because the API is callback-driven, mismatched `HMAC_params` tables can corrupt results or memory. The feature guards also mean some builds may silently exclude the abstraction unless all dependent modules are configured consistently.

## Test/Build Signals
The preprocessor condition at the top is the main build signal. Tests should cover both incremental and one-shot usage, especially with MD5-based callers that expect exact output lengths such as `HMAC_MD5_LENGTH`.

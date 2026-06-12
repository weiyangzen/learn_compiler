# Research: sources/cmake/Utilities/cmcurl/lib/vauth/ntlm.c

## Purpose
This file is libcurl's non-SSPI NTLM implementation. It parses Type 2 challenges, constructs Type 1 and Type 3 messages, and manages the small amount of state needed to complete NTLM or NTLMv2 authentication without Windows SSPI.

## Important APIs and Data Structures
- `Curl_auth_is_ntlm_supported`: returns `TRUE` when this backend is built.
- `Curl_auth_decode_ntlm_type2_message`: validates an NTLM Type 2 blob, stores flags and nonce, and optionally extracts Target Info.
- `Curl_auth_create_ntlm_type1_message`: constructs the initial negotiate blob.
- `Curl_auth_create_ntlm_type3_message`: constructs the authenticate blob using NTLMv1 or NTLMv2 response helpers.
- `Curl_auth_cleanup_ntlm`: frees cached Target Info and resets state.
- Internal helpers:
  - `ntlm_decode_type2_target` parses the optional Target Info security buffer from Type 2.
  - `unicodecpy` expands ASCII bytes into little-endian UTF-16LE pairs.
  - Debug-only `ntlm_print_flags` and `ntlm_print_hex` aid local tracing.
- `struct ntlmdata` from `vauth.h` stores `flags`, `nonce[8]`, `target_info_len`, and `target_info` on this backend.
- Numerous `NTLMFLAG_*` constants encode negotiate features and message interpretation.

## Control Flow
The handshake begins with `Curl_auth_create_ntlm_type1_message`, which resets prior NTLM state and emits a fixed 32-byte Type 1 header advertising OEM strings, target request, NTLM key, NTLM2 key, and always-sign support. It intentionally sends empty workstation and domain strings.

After receiving a Type 2 challenge, `Curl_auth_decode_ntlm_type2_message` validates the signature and message type, records the negotiate flags, copies the eight-byte server nonce, and, if the server advertises target info, extracts and stores that block for NTLMv2 response generation.

`Curl_auth_create_ntlm_type3_message` then splits `userp` into domain plus username, chooses Unicode or OEM string encoding from server flags, and selects NTLMv2 when `NTLMFLAG_NEGOTIATE_NTLM2_KEY` is present. In the NTLMv2 branch it generates entropy, computes NT and NTLMv2 hashes, creates LMv2 and NTLMv2 responses, and uses stored Target Info. Otherwise it falls back to NTLMv1 LM/NT responses. It then assembles the final Type 3 message with response buffers first, followed by domain, user, and a fixed `"WORKSTATION"` hostname intended to avoid leaking the real host name.

## Dependencies
- `vauth/vauth.h` for state and exported prototypes.
- `curl_ntlm_core.h` for cryptographic primitives such as `Curl_ntlm_core_mk_nt_hash`, `Curl_ntlm_core_mk_ntlmv2_hash`, and response builders.
- `rand.h` for nonce/entropy generation.
- `curl_endian.h` for little-endian field reads.
- `curlx/strdup.h` and `curl_trc.h` for utility and diagnostics.

## Integration Points
- `vauth.c` stores `struct ntlmdata` as connection metadata and provides separate keys for origin and proxy NTLM state.
- SMB feature reporting in `version.c` is tied to `USE_CURL_NTLM_CORE`, so this backend influences both auth and protocol capability.
- Higher-level protocol code is expected to base64-wrap these raw Type 1/2/3 blobs separately.

## Risks
- The Type 1 message always sends empty host/domain fields, which is deliberate for privacy and compatibility but may not satisfy unusual servers.
- The implementation trusts server flags to choose Unicode and NTLMv2 behavior; broken peers can trigger fallback incompatibilities.
- Message assembly uses a fixed `NTLM_BUFSIZE` and explicit bounds checks. The checks are present, but long usernames/domains can still fail late with `CURLE_TOO_LARGE`.
- NTLMv1 remains available for compatibility, which carries known security weakness relative to NTLMv2.

## Test and Build Signals
- Compiled only when `USE_NTLM` is enabled and `USE_WINDOWS_SSPI` is not.
- Extensive inline protocol layout comments document expected byte offsets, making regression tests against captured fixtures practical.
- Debug tracing is compiled out by default with `DEBUG_ME 0`, so most production confidence must come from integration tests rather than runtime logs.

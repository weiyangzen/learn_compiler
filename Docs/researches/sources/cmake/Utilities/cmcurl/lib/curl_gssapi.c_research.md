# Research: sources/cmake/Utilities/cmcurl/lib/curl_gssapi.c
## Purpose
Wraps GSS-API security-context creation, teardown, and verbose error reporting for curl authentication flows. It also includes a debug-only stub path that can emulate certain GSS negotiations for tests.

## Important APIs/Data Structures
Exported symbols are `Curl_spnego_mech_oid`, `Curl_krb5_mech_oid`, `Curl_gss_init_sec_context()`, `Curl_gss_delete_sec_context()`, and `Curl_gss_log_error()` when verbose logging is enabled. The debug stub introduces `struct stub_gss_ctx_id_t_desc`, which tracks staged fake context negotiation, supported mechanisms, flags, and expected credentials.

## Control Flow
Normal runtime flow builds `req_flags` from curl settings, then delegates to `gss_init_sec_context()` or `gss_delete_sec_context()`. In debug builds, setting `CURL_STUB_GSS_CREDS` diverts calls into stub implementations that synthesize base64-shaped tokens and emulate KRB5/NTLM continuation states. Verbose error logging repeatedly calls `gss_display_status()` to expand major and minor codes into a single info message.

## Dependencies
The file depends on `curl_gssapi.h`, `curl_trc.h`, `curlx/strcopy.h`, and system GSS headers/types from `curl_setup.h`. Optional Windows allocator support comes from `<gssapi/gssapi_alloc.h>`.

## Integration Points
This code is a shared helper layer for higher-level authentication modules such as SASL GSSAPI or HTTP negotiate/spnego code. It translates curl options like delegation policy flags into GSS request flags and provides common error rendering for user-visible diagnostics.

## Risks
The stub path is test-focused and intentionally incomplete, so accidental reliance outside debug scenarios would be dangerous. Real behavior is also platform- and implementation-specific because allocator conventions and available flags vary between GSS libraries. Error handling uses several nested GSS calls, so resource-release correctness matters.

## Test/Build Signals
`HAVE_GSSAPI` gates the entire file. `DEBUGBUILD`, `CURLVERBOSE`, `HAVE_GSSGNU`, `_WIN32`, and `GSS_S_BAD_MIC` alter allocator and stub behavior, while `CURL_STUB_GSS_CREDS` is an explicit test hook. Delegation-flag handling and verbose error expansion are concrete behavior points worth regression coverage.

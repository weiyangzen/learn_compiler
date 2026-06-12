# Research: sources/cmake/Utilities/cmcurl/lib/curl_gssapi.h
## Purpose
Declares curl's common GSS-API wrapper surface for security-context management and diagnostics. It centralizes mechanism OIDs, context lifecycle helpers, and protection-level constants used by authentication code.

## Important APIs/Data Structures
When `HAVE_GSSAPI` is defined, the header exports `Curl_spnego_mech_oid`, `Curl_krb5_mech_oid`, `Curl_gss_init_sec_context()`, `Curl_gss_delete_sec_context()`, and `Curl_gss_log_error()`. It also defines `GSSAUTH_P_NONE`, `GSSAUTH_P_INTEGRITY`, and `GSSAUTH_P_PRIVACY`.

## Control Flow
There is no direct runtime logic here, but the header offers both a real logging prototype and a no-op logging macro when `CURLVERBOSE` is not enabled. That keeps callers simple while allowing builds without verbose support to compile out diagnostic work.

## Dependencies
It includes `curl_setup.h` and `urldata.h`, and therefore inherits GSS type availability from the configured curl build. The function signatures depend on `Curl_easy` and GSS opaque types.

## Integration Points
Any curl authentication module using SPNEGO or Kerberos-style exchanges can include this header to get consistent context management and mechanism identifiers. The protection-level constants are part of the contract with security-message builders.

## Risks
The entire surface disappears when `HAVE_GSSAPI` is absent, so callers must be properly feature-gated. The no-op logging macro can also hide missing diagnostics in non-verbose builds.

## Test/Build Signals
`HAVE_GSSAPI` and `CURLVERBOSE` are the key build signals. Tests should ensure callers behave correctly both with real diagnostics and with the logging macro compiled away.

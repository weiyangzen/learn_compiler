# Research: sources/cmake/Utilities/cmcurl/lib/curl_sspi.h

## Purpose
- Declares the Windows SSPI support surface used by authentication code and centralizes compatibility constants missing from some SDK or MinGW versions.

## Important APIs/Data Structures
- Declares `Curl_sspi_global_init`, `Curl_sspi_global_cleanup`, `Curl_override_sspi_http_realm`, `Curl_create_sspi_identity`, and `Curl_sspi_free_identity`.
- Exposes the global `PSecurityFunctionTable Curl_pSecFn`.
- Defines service-provider name macros such as `SP_NAME_NTLM`, `SP_NAME_NEGOTIATE`, and compatibility constants like `ISC_REQ_USE_HTTP_STYLE`, `SEC_E_INVALID_PARAMETER`, and `KERB_WRAP_NO_ENCRYPT`.

## Control Flow
- Header is active only for `USE_WINDOWS_SSPI`.
- Runtime flow is external to the header; the preprocessor logic is what matters here, especially compatibility definitions for older Windows SDK environments.

## Dependencies
- Includes `curl_setup.h` and `<sspi.h>`.

## Integration Points
- Used by Windows auth implementations that need the SSPI dispatch table and identity helpers without depending directly on platform-version quirks.
- The locally defined constants reduce friction when building against older MinGW/SDK combinations.

## Risks
- Because it paper-fixes SDK gaps, future SDK updates may change which compatibility definitions are active.
- Declaring functions like `Curl_override_sspi_http_realm` here means consumers may rely on behavior implemented outside this specific file set.

## Test/Build Signals
- Strongest build signal is Windows SDK/MinGW compatibility across versions.
- No runtime tests are defined in the header; coverage comes from Windows auth feature builds and auth integration tests.


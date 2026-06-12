# Research: sources/cmake/Utilities/cmcurl/lib/arpa_telnet.h

## Purpose
This header provides curl-local Telnet protocol constants and optional human-readable lookup tables used by the Telnet implementation without relying on a system `arpa/telnet.h`.

## Important APIs/Data Structures
- Defines Telnet option codes such as `CURL_TELOPT_BINARY`, `CURL_TELOPT_ECHO`, `CURL_TELOPT_NAWS`, and `CURL_TELOPT_NEW_ENVIRON`.
- Defines command bytes such as `CURL_WILL`, `CURL_WONT`, `CURL_DO`, `CURL_DONT`, `CURL_SB`, and `CURL_IAC`.
- Validation macros `CURL_TELOPT_OK(x)` and `CURL_TELCMD_OK(x)` gate bounds checks.
- Under `CURLVERBOSE`, static string tables `telnetoptions[]` and `telnetcmds[]` support trace output.

## Control Flow
There is no runtime control flow beyond macro expansion. Callers use the constants to parse and emit Telnet negotiation bytes. In verbose builds, macros like `CURL_TELOPT(x)` and `CURL_TELCMD(x)` map protocol numbers to descriptive names for diagnostics.

## Dependencies
- Entire header is disabled by `CURL_DISABLE_TELNET`.
- No external types are required beyond standard integer-compatible macro use.

## Integration Points
- Intended for curl's Telnet protocol implementation as a self-contained protocol constant source.
- Verbose string helpers integrate with debug logging paths without adding runtime cost to non-verbose builds.

## Risks
- Static string tables assume indices match the protocol constants exactly; any constant drift would corrupt diagnostics.
- Because this is a curl-private compatibility header, it must stay aligned with the Telnet protocol semantics expected by the implementation file.

## Test/Build Signals
- The verbose-only string tables indicate the Telnet stack is expected to produce protocol-level traces in debug scenarios.
- `CURL_NTELOPTS 40` and maximum-value macros provide a clear build-time contract for bounds checking and parser tests.

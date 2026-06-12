# Research: sources/gcc/gcc/diagnostics/url.h

## Purpose
`url.h` is a small diagnostics policy header that defines whether GCC diagnostics should embed terminal hyperlinks and, if so, which escape-sequence termination format to use.

## Important APIs/Data Structures
- `diagnostic_url_rule_t` is the user-facing policy enum with `DIAGNOSTICS_URL_NO`, `DIAGNOSTICS_URL_YES`, and `DIAGNOSTICS_URL_AUTO`.
- `enum diagnostic_url_format` is the printer-facing format enum with `URL_FORMAT_NONE`, `URL_FORMAT_ST`, and `URL_FORMAT_BEL`.
- `URL_FORMAT_DEFAULT` names the default hyperlink termination mode, currently `URL_FORMAT_BEL`.
- `determine_url_format(diagnostic_url_rule_t)` is the exported decision function that converts user policy into a concrete format.

## Control Flow
- This file contains declarations and constants only.
- Typical control flow is: option parsing records a `diagnostic_url_rule_t`, printer or diagnostics setup calls `determine_url_format`, and downstream pretty-printer code enables or suppresses hyperlink emission based on the returned `diagnostic_url_format`.

## Dependencies
- Self-contained aside from standard GCC type environment; it does not include other headers.
- Conceptually depends on pretty-printer support for terminal hyperlinks, but that dependency is indirect through the declared API.

## Integration Points
- Used by diagnostics sinks and printers that want to preserve or clone URL capability, such as the text diagnostics sink.
- Bridges command-line or context-level URL policy and concrete printer behavior.

## Risks
- The header is tiny, so the main risk is semantic drift: callers may treat `AUTO` or the default format differently if the implementation contract is not kept synchronized.
- Because this file exposes stable enums, changing numeric values or the default format would have broad integration impact.

## Test/Build Signals
- No tests or implementation are present here.
- Build signal is interface-level: any source relying on URL policy or printer hyperlink support compiles against these enum names and the `determine_url_format` declaration.

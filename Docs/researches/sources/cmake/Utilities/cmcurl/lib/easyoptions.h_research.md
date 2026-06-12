# Research: sources/cmake/Utilities/cmcurl/lib/easyoptions.h

## Purpose
Declares the generated easy-option metadata table and its debug-only consistency checker.

## Important APIs/data structures
- `extern const struct curl_easyoption Curl_easyopts[];`
- `int Curl_easyopts_check(void);` under `DEBUGBUILD`.

## Control flow
- No runtime logic in the header.

## Dependencies
- Implemented by [`easyoptions.c`](sources/cmake/Utilities/cmcurl/lib/easyoptions.c).

## Integration points
- Used by [`easygetopt.c`](sources/cmake/Utilities/cmcurl/lib/easygetopt.c) and any other runtime option-introspection code.

## Risks
- Minimal; the main hazard is consumers assuming the checker exists in non-debug builds.

## Test/build signals
- Debug builds can assert generated-table consistency through the declared checker.

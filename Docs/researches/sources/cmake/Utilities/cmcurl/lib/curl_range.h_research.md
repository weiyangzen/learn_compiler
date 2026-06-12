# Research: sources/cmake/Utilities/cmcurl/lib/curl_range.h
## Purpose
Declares curl's internal range parser entry point. It gives transfer setup code a single function for normalizing textual range configuration into request-state fields.

## Important APIs/Data Structures
The header exports `CURLcode Curl_range(struct Curl_easy *data);` and includes `urldata.h` so the implementation can manipulate request/session state. No new structs are defined.

## Control Flow
There is no implementation logic here. Callers invoke the function before performing a range-capable transfer and then inspect the mutated state inside `Curl_easy`.

## Dependencies
It includes `curl_setup.h` and `urldata.h`. That tight coupling reflects that the parser operates directly on curl's internal transfer state rather than returning a standalone parse object.

## Integration Points
FTP and FILE code paths include this header when they need range support. It is an internal API, not a public option parser.

## Risks
Because the API mutates handle state in place, callers must ensure the relevant `Curl_easy` fields are initialized consistently before use. Any future protocol wanting richer multi-range semantics would outgrow this narrow interface.

## Test/Build Signals
There are no local feature guards, but the implementation is conditional. Tests should confirm that callers see the expected state mutations after successful parsing and that errors leave state in a predictable condition.

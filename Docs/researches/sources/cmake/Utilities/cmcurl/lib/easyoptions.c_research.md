# Research: sources/cmake/Utilities/cmcurl/lib/easyoptions.c

## Purpose
Provides the generated canonical table of easy options used for runtime option introspection and debug consistency checks.

## Important APIs/data structures
- `const struct curl_easyoption Curl_easyopts[]`: alphabetically ordered table entries containing option name, `CURLOPT_*` id, value category (`CURLOT_*`), and flags such as `CURLOT_FLAG_ALIAS`.
- `Curl_easyopts_check()`: debug-only sanity check that the generated table matches the header-defined option count.

## Control flow
- The main body is static data, not executable logic.
- `Curl_easyopts_check()` verifies that `CURLOPT_LASTENTRY % 10000` matches the expected generated count (`328 + 1` including the sentinel).

## Dependencies
- Generated from `optiontable.pl`, as the file comment states.
- Declared by [`easyoptions.h`](sources/cmake/Utilities/cmcurl/lib/easyoptions.h).
- Consumed by [`easygetopt.c`](sources/cmake/Utilities/cmcurl/lib/easygetopt.c).

## Integration points
- Serves as the source of truth for `curl_easy_option_by_*` APIs.
- Alias flags inform higher-level lookup semantics.

## Risks
- Being generated, manual edits are explicitly forbidden and would likely be overwritten.
- The debug count check is coarse; it catches drift in option count but not necessarily wrong ordering or metadata on individual entries.

## Test/build signals
- The file’s generated banner and `Curl_easyopts_check()` are the main maintenance safeguards.
- Runtime option lookup tests depend on this table being ordered and terminated correctly.

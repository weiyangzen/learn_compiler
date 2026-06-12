# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/string_conversion.c

## Purpose
Implements liblzma’s filter-chain string parser and stringifier. It turns human-readable filter descriptions into `lzma_filter[]` arrays and can also render filter arrays or filter capability listings back to strings.

## Important APIs/Data Structures
- `lzma_str_to_filters()`: public parser from string to `lzma_filter[]`.
- `lzma_str_from_filters()`: public formatter from `lzma_filter[]` to string.
- `lzma_str_list_filters()`: public lister for supported filters and their options.
- `lzma_str`: internal growable string buffer.
- `name_value_map`, `option_map`, and the internal filter-name map: describe option names, value domains, offsets into option structs, and encoder/decoder visibility.

## Control Flow
Parsing walks the input token by token, identifies filters, allocates option structures, parses option values through the `option_map` tables, optionally validates the full chain with `lzma_validate_chain()`, and reports the error position on failure. Stringification iterates the filter array, maps IDs back to names, optionally emits getopt-long syntax, and serializes each option through the same metadata tables. Listing mode reuses the same metadata but emits either names only or names plus supported option skeletons.

## Dependencies
Depends on shared liblzma filter option structures and numerous feature macros that gate BCJ, Delta, and LZMA-family filters. Uses `lzma_alloc`, `lzma_free`, `lzma_validate_chain`, and filter-ID constants from common headers.

## Integration Points
This file is the textual interface layer for applications that want to expose liblzma configuration via CLI flags, config files, or scripting APIs. Its output/input formats align with `xz`-style filter syntax, including a getopt-long mode.

## Risks
It is easy for behavior to drift if filter option structs or supported filters change without updating the metadata tables. Some validation is optional via `LZMA_STR_NO_VALIDATION`, which means callers can parse syntactically valid but semantically bad chains. Memory ownership is delicate because failed parses must free only the successfully allocated option structs.

## Test/Build Signals
Feature-macro coverage matters here: supported filters change with build configuration. The file surfaces detailed user-facing errors and error positions, so parser round-trip tests, option-boundary tests, and conditional-build tests are the strongest signals.

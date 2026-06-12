# Research: sources/gcc/gcc/input.cc

## Purpose
`input.cc` is GCC's implementation layer for source-location handling on top of the line-map subsystem. It turns opaque `location_t` values into human-readable file/line/column data, extracts source text spans for diagnostics, builds compound locations with ranges and discriminators, exposes debugging dumps for line tables, tracks adjacent string-literal concatenations, and provides selftests for location, UTF-8, and lexer substring behavior.

## Important APIs/data structures
- Global state: `location_t input_location`, `line_maps *line_table`, and `line_maps *saved_line_table` provide the active source-position state and a GC-rooted backup used by selftests.
- `expand_location_1` is the core resolver. It unwraps adhoc locations, chooses spelling vs expansion-point resolution, handles caret/start/finish aspects for ranged locations, and converts reserved builtin locations to `"<built-in>"`.
- Public location APIs: `expand_location`, `expand_location_to_spelling_point`, `expansion_point_location`, `expansion_point_location_if_in_system_header`, `make_location`, `location_with_discriminator`, `location_with_discriminator_components`, and `get_discriminator_components_from_loc`.
- Diagnostic helpers: `get_source_text_between` reconstructs source text across one or more lines via `diagnostics::file_cache`, and `location_compute_display_column` converts byte columns to display columns with `cpp_char_column_policy`.
- Introspection helpers: `dump_line_table_statistics` summarizes `linemap_stats`, while `dump_location_info` renders ordinary maps, macro maps, reserved ranges, and adhoc ranges.
- String-literal tracking: `string_concat` owns GC-allocated copied token locations; `string_concat_db` stores them in a GC hash map keyed by canonicalized starting spelling locations.
- String-subrange logic: `get_substring_ranges_for_loc` and `get_location_within_string` re-lex source text to map characters inside string literals back to source ranges.
- Selftest harness under `#if CHECKING_P`: `line_table_case`, `line_table_test`, `for_each_line_table_case`, and `input_cc_tests` exercise boundary locations, macro/string diagnostics, UTF-8 width calculations, and overflow cases.

## Control flow
- Location expansion starts in public wrappers and funnels into `expand_location_1`. That function normalizes adhoc locations, optionally unwinds macro spellings to the first non-reserved location, resolves through libcpp line maps, recursively resolves range endpoints when the caller asks for start/finish, and emits an `expanded_location`.
- Source-text extraction first resolves spelling endpoints, rejects mismatched files or invalid column ranges, then either slices a single line directly or iterates line-by-line with an obstack to assemble a normalized multi-line snippet.
- System-header-aware diagnostics call `expansion_point_location_if_in_system_header`, which only rewrites a location if the original is in a system header and the macro expansion point is not.
- Compound-location creation preserves source ranges and optional adhoc block data, then delegates to `line_table` storage for combined locations and discriminator encoding.
- Location-dump code walks all ordinary maps from low to high addresses, rendering line contents and numeric column positions, then walks macro maps in reverse location order to show token mapping internals.
- String-concatenation recording canonicalizes the first token's spelling start location and skips reserved keys to avoid collisions; lookup applies the same canonicalization before reading the GC hash map.
- The selftest entry point `input_cc_tests` runs focused unit tests plus a matrix over different `default_range_bits` and starting locations, covering tricky line-map boundaries and lexer-derived substring locations.

## Dependencies
- Includes `line-map` functionality indirectly through headers and relies heavily on `linemap_*` APIs, `expanded_location`, map structs, range extraction, and discriminator storage.
- Uses diagnostics support from `diagnostic.h` and `diagnostics/file-cache.h` for source retrieval, display-column computation, and developer-facing `inform` output.
- Depends on libcpp facilities from `cpplib.h`, including `cpp_reader`, UTF-8 validation/width helpers, token kinds, and column policies.
- Uses GCC runtime infrastructure such as GGC allocation, hash maps, obstacks, translated strings from `intl.h`, and selftest utilities from `selftest.h`.

## Integration points
- Front ends and diagnostics use `input_location`, `expand_location*`, `LOCATION_*` macros from `input.h`, `get_source_text_between`, and display-column helpers to anchor errors and notes in source.
- Libcpp rich-location code calls the exported symbol `linemap_client_expand_location_to_spelling_point`, so host tools linked against `libcommon.a` resolve location expansion through this file.
- AutoFDO and profile-sensitive code can attach hierarchical discriminators via the location APIs declared here and in `input.h`.
- Lexer/string diagnostic machinery integrates with `string_concat_db` and `get_location_within_string` to point into concatenated or escaped string literals precisely.
- Developer debugging and selftests use `dump_line_table_statistics`, `dump_location_info`, and `input_cc_tests` to validate line-map behavior.

## Risks
- The implementation is highly coupled to GCC's line-map encoding rules; mistakes in spelling vs expansion-point choice can suppress diagnostics or attribute them to confusing macro locations.
- `get_source_text_between` and string-subrange routines depend on file-cache content and exact column accounting; malformed columns, missing files, or multibyte edge cases cause early `NULL`/error returns rather than degraded partial output.
- `string_concat_db` intentionally drops reserved-key locations, so consumers cannot rely on concatenation metadata for builtin/reserved tokens.
- The location-dump path is debug-oriented and emits `inform` calls while traversing macro maps; using it in unexpected contexts could produce noisy diagnostics.
- Hierarchical discriminator packing is bounded by fixed bit widths enforced with `gcc_assert`; overlarge components fail hard in checking builds and could truncate semantically if callers bypass the contract elsewhere.

## Test/build signals
- `#if CHECKING_P` contains an extensive embedded selftest suite, culminating in `input_cc_tests`, which is a strong signal that this file is expected to be built in checking/selftest configurations.
- Tests cover line-table boundary conditions, UTF-8 validation and display widths, macro/string literal location reconstruction, and specific regression behavior like line-offset overflow.
- The file includes GGC annotations (`GTY`) and friend hooks for generated type machinery, indicating build integration with GCC's `gengtype` pipeline and garbage-collected runtime.

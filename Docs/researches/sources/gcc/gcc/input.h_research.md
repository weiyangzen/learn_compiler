# Research: sources/gcc/gcc/input.h

## Purpose
`input.h` declares GCC's public interface for source-location management. It exposes global line-map state, reserved-location constants, location expansion helpers, source-range and discriminator APIs, system-header/macro queries, debug dump entry points, and the GC-tracked string-concatenation metadata structures used by diagnostics and lexing support.

## Important APIs/data structures
- Global declarations: `line_maps *line_table`, `line_maps *saved_line_table`, and `location_t input_location`.
- Reserved locations: `UNKNOWN_LOCATION` and `BUILTINS_LOCATION`, plus the `STATIC_ASSERT` tying them to `RESERVED_LOCATION_COUNT`.
- `special_fname_builtin()` returns the display label for builtin locations.
- Core APIs: `expand_location`, `expand_location_to_spelling_point`, `expansion_point_location`, `expansion_point_location_if_in_system_header`, `location_compute_display_column`, and `get_source_text_between`.
- Discriminator APIs: `location_with_discriminator`, `has_discriminator`, `get_discriminator_from_loc`, plus hierarchical support through `discriminator_components`, bit-width/shift/mask macros, `location_with_discriminator_components`, and `get_discriminator_components_from_loc`.
- Convenience macros and inline helpers: `LOCATION_FILE`, `LOCATION_LINE`, `LOCATION_COLUMN`, `LOCATION_LOCUS`, `LOCATION_BLOCK`, `RESERVED_LOCATION_P`, `in_system_header_at`, `from_macro_expansion_at`, `from_macro_definition_at`, `get_pure_location`, `get_start`, and `get_finish`.
- Compound-location constructors: `make_location(location_t, location_t, location_t)` and `make_location(location_t, source_range)`.
- GC-managed metadata classes: `string_concat` stores copied location arrays for one concatenation; `string_concat_db` records and retrieves concatenation groups through a `hash_map<location_hash, string_concat *>`.
- `location_hash` is a macro alias for an `int_hash` specialization, intentionally chosen as a preprocessor macro to avoid `gengtype` code-generation problems described in the comment.

## Control flow
- Callers generally treat this header as the gateway into location services implemented in `input.cc`. A frontend or diagnostic path gets a `location_t`, then uses inline predicates/macros to decide whether it came from macros/system headers, and finally calls expansion helpers when it needs user-visible file/line/column data.
- Range-aware callers use `get_start`, `get_finish`, and `make_location` to build or unpack composite locations around a caret.
- Profile or optimization code can build a structured discriminator by filling `discriminator_components`, then packaging it through `location_with_discriminator_components`; consumers later decode it with `get_discriminator_components_from_loc`.
- String-literal consumers instantiate `string_concat_db`, record adjacent literal locations as they are lexed, and later query by location to recover the original token list.

## Dependencies
- Includes `line-map.h`, so the entire API surface is built on GCC's line-map types such as `location_t`, `expanded_location`, `source_range`, and line-map query helpers.
- Forward-declares `diagnostics::file_cache` and refers to `cpp_char_column_policy`, making the display-column and source-text APIs depend on GCC diagnostics plus libcpp column policy types.
- Uses GCC GC/type-generation annotations (`GTY`) and GCC container types like `hash_map`.

## Integration points
- Parsers, lexers, and diagnostic subsystems include this header to share a single contract for current input location and user-visible source mapping.
- `LOCATION_*` macros and inline predicates provide low-friction access for older call sites that need quick source metadata without directly manipulating line-map internals.
- AutoFDO and related profile consumers integrate through the hierarchical discriminator definitions here; the explicit bit layout documents the contract for encoding duplication/copy metadata into locations.
- `string_concat_db` gives the lexer and higher-level diagnostics a stable place to exchange string-literal concatenation metadata.
- Debugging and developer tooling integrate through `dump_line_table_statistics` and `dump_location_info`.

## Risks
- The API exposes global mutable state (`line_table`, `input_location`), so correctness depends on phase ordering and disciplined updates elsewhere in GCC.
- Macro-heavy convenience accessors like `LOCATION_LOCUS` and `LOCATION_BLOCK` hide line-table lookups and adhoc-location decoding, which can make misuse easy in performance-sensitive or partially initialized contexts.
- The discriminator bit layout is fixed-width and encoded in macros rather than a stronger type, so external callers must respect the field maxima manually.
- The `location_hash` preprocessor workaround is build-system sensitive; changing it casually risks breaking `gengtype` or GC descriptor generation.

## Test/build signals
- The header contains a detailed comment documenting a real `gengtype` regression (`PR103157`) and the workaround, signaling that build-time code generation compatibility is part of the interface contract.
- `GTY` annotations on globals and classes indicate that any changes here participate in GCC garbage-collection and precompiled-header infrastructure.
- The declarations line up with selftests implemented in `input.cc`, especially around discriminators, string concatenation, location building, and display-column behavior.

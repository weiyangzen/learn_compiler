# Research: sources/gcc/libcpp/charset.cc

## Purpose

`charset.cc` is libcpp's central implementation for character set handling, Unicode escape decoding, identifier validation, string and character literal interpretation, source-input transcoding, and display-width utilities. It bridges translation-phase concerns from physical file bytes into the preprocessor's internal source charset, and later from source charset into the configured execution, wide, UTF-8, UTF-16, and UTF-32 literal encodings.

## Important APIs and Data Structures

### Core conversion helpers

- `one_utf8_to_cppchar` and `one_cppchar_to_utf8` decode and encode a single Unicode scalar value between UTF-8 byte streams and `cppchar_t`.
- `one_utf8_to_utf16`, `one_utf16_to_utf8`, `one_utf8_to_utf32`, and `one_utf32_to_utf8` implement custom per-codepoint conversions used even when `iconv` exists.
- `conversion_loop` is the generic driver that repeatedly applies a one-codepoint converter and grows the destination buffer on `E2BIG`.
- `convert_using_iconv` is the fallback full-buffer converter for charset pairs not covered by the built-in UTF converters.

### Conversion state

- `_cpp_strbuf` is the resizable byte buffer used throughout conversion and literal interpretation.
- `cpp_conversion` records a conversion-pair string, the implementation function, and a fake `iconv_t` value used to encode endianness for custom converters.
- `cset_converter` instances stored on `cpp_reader` represent active source-to-target conversion pipelines for narrow, UTF-8, UTF-16, UTF-32, wide, and reverse conversions.

### Unicode classification and normalization

- `ucnrange` entries from `ucnid.h` store identifier-validity flags, combining class, and range end codepoint.
- `normalize_state` is updated while scanning identifiers so the lexer can track NFC/NFKC-related validity and combining-class ordering.
- `hangul_syllables`, `hangul_count`, `uname2c_tree`, `uname2c_dict`, `uname2c_generated`, and `uname2c_pairs` support Unicode character-name lookup for `\N{...}` escapes.

### Public or externally used entry points

- `cpp_init_iconv` and `_cpp_destroy_iconv` initialize and release charset converters on a `cpp_reader`.
- `cpp_host_to_exec_charset` maps a host basic-source character into the configured narrow execution charset.
- `_cpp_valid_ucn` parses and validates `\u`, `\U`, and `\N{...}` escapes, emitting diagnostics and identifier checks.
- `_cpp_valid_utf8` validates one UTF-8 extended character in tokenization contexts.
- `cpp_valid_utf8_p` validates an entire byte buffer as UTF-8 under GCC's stricter Unicode limits.
- `cpp_interpret_string`, `cpp_interpret_string_ranges`, `cpp_interpret_string_notranslate`, and `cpp_translate_string` convert string-literal spellings into execution-encoding buffers or source-location mappings.
- `cpp_valid_identifier` checks whether a fully formed identifier is valid without emitting diagnostics.
- `cpp_interpret_charconst` computes the numeric value of character constants after charset conversion.
- `_cpp_interpret_identifier` normalizes identifiers containing UCNs into source-charset bytes for hash-table lookup.
- `_cpp_convert_input` converts an entire source file from the configured input charset into libcpp's internal source charset and strips a UTF-8 BOM.
- `cpp_wcwidth`, `cpp_is_combining_char`, and `cpp_is_printable_char` expose Unicode display and classification helpers for diagnostics and layout.

## Control Flow

### Charset-converter setup

`cpp_init_iconv` chooses default narrow and wide execution encodings from `cpp_reader` options, then calls `init_iconv_desc` for each needed target charset. `init_iconv_desc` first short-circuits identical charset pairs, then checks the built-in UTF conversion table, and only then falls back to `iconv_open`. This means libcpp strongly prefers deterministic in-tree Unicode conversions for UTF-8/16/32 paths.

### UCN and named escape validation

`_cpp_valid_ucn` is the main parser for universal character names. It distinguishes fixed-width `\uNNNN`, `\UNNNNNNNN`, delimited `\u{...}`, and named `\N{...}` forms; parses digits or Unicode names; checks for surrogate values, low codepoint restrictions, UCS upper-bound violations, and identifier-position rules; and updates normalization state via `ucn_valid_in_identifier`. Named escapes first attempt strict Unicode-name lookup through `_cpp_uname2c`, then optionally perform loose matching through `_cpp_uname2c_uax44_lm2` to produce a corrective note.

### Identifier handling

`ucn_valid_in_identifier` performs a binary search over `ucnranges` and interprets standard-version flags (`C99`, `C11`, `CXX23`, and continuation-only variants) against current parser options. It also updates normalization state by checking combining-class monotonicity and contextual NFC hazards. This same logic is reused for both decoded UCNs and directly encoded UTF-8 characters via `_cpp_valid_utf8` and `cpp_valid_identifier`.

### Literal interpretation

`cpp_interpret_string_1` is the central literal pipeline. For each token fragment it strips prefixes such as `u8`, `u`, `U`, `L`, and raw-string markers, chooses a `cset_converter` via `converter_for_type`, copies spans of ordinary source bytes through the converter, and dispatches backslash escapes to `convert_escape`. `convert_escape` fans out to `convert_ucn`, `convert_hex`, `convert_oct`, or single-character escape handling, while also optionally tracking source ranges byte-by-byte. The final buffer is NUL-terminated with `emit_numeric_escape`.

### Character constants

`cpp_interpret_charconst` first reuses string interpretation, then converts the resulting encoded bytes to a numeric constant. `narrow_str_to_charconst` packs narrow character bytes big-endian into a `cppchar_t` and diagnoses multicharacter or non-encodable cases. `wide_str_to_charconst` reconstructs a target-endian wide code unit and diagnoses overflow or illegal prefixed multicharacter forms.

### Input-file conversion

`_cpp_convert_input` converts an entire source file from the externally configured input charset to `SOURCE_CHARSET` using `init_iconv_desc` plus either the built-in converter or `iconv`. It appends padding and a synthetic line terminator expected by later scanners, then strips a UTF-8 BOM with `cpp_check_utf8_bom`.

### Display-width helpers

`cpp_display_width_computation` walks UTF-8 text one codepoint at a time, expanding tabs, tolerating undecodable bytes, and asking a policy callback for display width. `cpp_wcwidth`, `cpp_is_combining_char`, and `cpp_is_printable_char` all share the generic `get_cppchar_property` binary-search helper over generated range tables.

## Dependencies

- Internal headers: `config.h`, `system.h`, `cpplib.h`, and `internal.h`.
- Optional C library conversion support through `iconv`, guarded by `HAVE_ICONV`.
- Generated Unicode metadata from `ucnid.h`, `uname2c.h`, `generated_cpp_wcwidth.h`, `combining-chars.inc`, and `printable-chars.inc`.
- GCC allocation and diagnostics utilities such as `XNEWVEC`, `XRESIZEVEC`, `cpp_error`, `cpp_warning`, `cpp_pedwarning`, `cpp_errno`, `encoding_rich_location`, and line-map helpers.
- Host-charset configuration macros such as `HOST_CHARSET_ASCII`, `HOST_CHARSET_EBCDIC`, `SOURCE_CHARSET`, and `LAST_POSSIBLY_BASIC_SOURCE_CHAR`.

## Integration Points

- `cpp_reader` option fields drive almost all mode decisions: charset names, endianness, character widths, standard version, identifier policy, and warning policy.
- The lexer and string-literal parser depend on `_cpp_valid_ucn`, `_cpp_valid_utf8`, `cpp_interpret_string`, and `cpp_interpret_charconst` for semantic validation and decoding.
- Identifier canonicalization feeds `_cpp_interpret_identifier` into the preprocessor hash table with `ht_lookup`.
- Diagnostic formatting uses `cpp_display_width_computation`, `cpp_wcwidth`, `cpp_is_combining_char`, and `cpp_is_printable_char` to align columns and reason about Unicode output safely.
- `combining-chars.inc` contributes directly to `cpp_is_combining_char`; any regeneration of that table changes display and identifier-adjacent Unicode behavior without changing hand-written control flow here.

## Risks

- Behavior depends on a mix of built-in UTF conversion logic and platform `iconv`; non-UTF charset paths can vary by host library support and error behavior.
- The file intentionally supports obsolete 5-byte and 6-byte UTF-8 forms in `one_utf8_to_cppchar`, then relies on higher-level callers like `cpp_valid_utf8_p` to reject some modern-invalid sequences. New callers must understand that distinction.
- Range-to-source-location tracking in `cpp_interpret_string_ranges` only works when source and execution encodings are identical; callers that violate this precondition will get failure text rather than approximate mappings.
- Identifier normalization enforcement is partly table-driven and partly contextual. Regenerating Unicode tables or changing `check_nfc` behavior can subtly alter which identifiers are accepted.
- `cpp_host_to_exec_charset` assumes basic-source characters convert to exactly one execution byte; unusual execution charsets can trigger internal errors.
- Named Unicode escape parsing includes special-case loose matching and Hangul exceptions, which is hard to modify safely without Unicode conformance checks.

## Test/Build Signals

- `combining-chars.inc`, `generated_cpp_wcwidth.h`, and related Unicode tables are generated artifacts, so build reproducibility depends on generator scripts staying in sync with this consumer logic.
- `charset.cc` has explicit `#if HAVE_ICONV` and host-charset conditionals, so meaningful coverage requires at least ASCII-host and no-`iconv`/with-`iconv` build variants.
- The presence of many diagnostic branches for standards modes (`C99`, `C23`, `C++23`, `C++26`-adjacent options) suggests this file is validated primarily through lexer/preprocessor tests rather than standalone unit tests.
- The code contains multiple internal assertions and ICE diagnostics, which act as strong signals that malformed integration with line maps, converters, or location tracking should be caught during GCC testsuites or developer builds.

# Research: sources/gcc/gcc/go/gofrontend/lex.cc

## Purpose
`lex.cc` implements the gccgo frontend lexer runtime behind the `Lex` and `Token` interfaces declared in `lex.h`. It converts a `FILE*` input stream into token objects, tracks source locations through `Linemap`, performs Go-specific semicolon insertion, validates UTF-8 and Unicode identifier rules, parses numeric and string literals, and harvests comment-driven directives such as `//extern`, `//line`, `//go:linkname`, `//go:embed`, and pragma-style `//go:` annotations.

## Important APIs and Data Structures
- `Keywords` is a file-local lookup helper that maps sorted keyword spellings to `Keyword` enum values via `bsearch`, and also maps enum values back to strings for debugging.
- `Token` owns the per-token payload and implements destruction, copy, assignment, and debug printing. Integer and character literals use GMP `mpz_t`; float and imaginary literals use MPFR `mpfr_t`; operators and keywords store enums.
- `Lex::next_token()` is the main lexer entry point. It advances through the buffered source, returning one `Token` per call while preserving enough state to continue on subsequent calls.
- `Lex::get_line()` and `Lex::require_line()` manage a resizable line buffer and coordinate line starts with `Linemap::start_line`.
- Literal scanners are split into `gather_identifier`, `gather_number`, `gather_character`, `gather_string`, and `gather_raw_string`.
- Escape and Unicode helpers include `fetch_char`, `advance_one_utf8_char`, `advance_one_char`, `append_char`, `is_in_unicode_range`, `is_unicode_space`, `is_unicode_digit`, `is_unicode_letter`, and `is_unicode_uppercase`.
- Operator decoding is normalized through `three_character_operator`, `two_character_operator`, and `one_character_operator`, which translate raw characters into `Operator` enum values from `operator.h`.
- Comment handling is concentrated in `skip_c_comment`, `skip_cpp_comment`, and `gather_embed`.
- Large static Unicode tables (`unicode_space`, `unicode_digits`, `unicode_letters`, `unicode_uppercase_letters`) encode the language rules for identifiers, spacing, and export detection.

## Control Flow
`next_token()` is a line-buffered dispatch loop. It first ensures a current line exists, emits an inserted semicolon at EOF or newline when `add_semi_at_eol_` is set, then scans characters left to right. Fast ASCII cases handle whitespace, operators, punctuation, identifiers, literals, and comments. Non-ASCII bytes are decoded through UTF-8 helpers and routed either into identifier scanning or diagnostics.

Identifier scanning keeps consuming ASCII alphanumerics, underscore, and valid Unicode letters/digits. Invalid bytes are intentionally absorbed into the in-progress identifier after emitting diagnostics, and the sentinel substring `$INVALID$` is appended so later stages can suppress knock-on errors via `is_invalid_identifier`.

Number scanning supports decimal, binary, octal, hexadecimal, floating-point, and imaginary forms. It strips underscore separators opportunistically, tracks base-dependent validity, distinguishes old-style octal prefixes from decimal float/imaginative continuations, and delegates arbitrary-precision parsing to GMP/MPFR. After the main parse it also checks for malformed trailing exponents and consumes them with `skip_exponent` to keep the lexer synchronized.

Character and string scanning share `advance_one_char`, which interprets Go escapes, enforces quote-kind restrictions, and reports malformed octal, hex, or Unicode escape sequences. Raw string scanning instead uses raw UTF-8 decoding, discards `\r`, and may span lines.

Comment scanning is not passive. `skip_cpp_comment()` first validates the full UTF-8 contents of the line comment, then conditionally interprets directive forms if the comment begins at the logical start of the line. `//line` mutates file/line mapping state, `//extern` fills `extern_`, `//go:linkname` populates `linknames_`, `//go:embed` accumulates `embeds_`, and the remaining `//go:` verbs OR flags into `pragmas_`. `skip_c_comment()` can force semicolon insertion when a multiline comment contains a newline immediately after a semicolon-eligible token.

## Dependencies
- `go-system.h` provides project-wide support macros and low-level utilities.
- `go-diagnostics.h` supplies `go_error_at`, `go_warning_at`, `go_assert`, and `go_unreachable`.
- `lex.h` provides the public declarations and couples this file to `Keyword`, `GoPragma`, `Token`, and `Lex`.
- `go-linemap.h` is used indirectly through `lex.h` for `Location` and `Linemap`.
- GMP/MPFR are required for literal storage and printing (`mpz_*`, `mpfr_*`).
- Standard C/C++ runtime functions used here include `bsearch`, `strncmp`, `memcmp`, `memchr`, `memcpy`, `strtol`, and stdio file access.

## Integration Points
- The parser consumes `Lex::next_token()` and then queries side channels such as `extern_name()`, `get_and_clear_pragmas()`, `get_and_clear_linknames()`, and `get_and_clear_embeds()` to pick up directive metadata associated with upcoming declarations.
- `Token::print()` is a debugging aid used by diagnostics or parser tracing; its formatting depends on the same keyword and operator tables that drive lexing.
- `Lex::is_exported_name` and `Lex::is_exported_mangled_name` feed later frontend logic that distinguishes exported versus unexported identifiers, including Unicode-uppercase handling.
- The `Operator` enum mapping must remain synchronized with parser expectations and the `operator.h` declaration order.
- `//line` support modifies `Linemap` state, so all downstream diagnostics and AST locations depend on this file preserving consistent line accounting.

## Risks
- `Token` ownership is uneven. Numeric payloads are deep-copied and cleared, but identifier/string payloads are stored as raw `std::string*` and copied by pointer in the copy constructor and assignment operator, while `clear()` does not delete them. That implies intentional interning elsewhere or a leak-prone contract if callers assume ordinary ownership semantics.
- Keyword lookup relies on a sorted `Keywords::mapping_` table matching the `Keyword` enum order. Any drift between the enum and table silently breaks both lookup and debug printing.
- Directive parsing is line-position sensitive: `skip_cpp_comment()` ignores magic comments unless only spaces or tabs precede the `//`. Refactors around formatting or preprocessing could change semantics unexpectedly.
- The Unicode tables are embedded snapshots. If the frontend needs newer Unicode categories, this file requires manual regeneration, and stale tables would change what counts as a valid identifier or exported name.
- `gather_embed()` forbids multiline raw strings inside `//go:embed`, unlike ordinary raw string tokens. That divergence is intentional here but could surprise maintainers comparing directive syntax to general Go literal rules.
- Semicolon insertion is distributed across multiple scanners (`next_token`, `gather_identifier`, operator helpers, comment skipping). Bugs here can manifest as parser errors far from the actual lexing defect.

## Test and Build Signals
- The file is built as C++ and requires headers/libraries for GMP and MPFR, plus the project diagnostics and line-map infrastructure.
- There are strong internal invariants expressed via `go_assert` and `go_unreachable`, especially around enum/table synchronization and numeric parsing success paths.
- The presence of detailed diagnostics for malformed UTF-8, escapes, unterminated literals/comments, invalid numeric prefixes, and directive usage suggests lexer behavior is expected to be validated heavily by parser/front-end test suites, even though no standalone tests are defined in this file.
- The large Unicode tables and directive handling paths are natural regression targets for tokenization tests, particularly around Unicode identifiers, `//line` remapping, pragma propagation, and semicolon insertion across comments and EOF.

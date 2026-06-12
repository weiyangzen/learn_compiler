# Research: sources/gcc/gcc/cobol/lexio.h

## Purpose
`lexio.h` defines the buffer/span abstractions and the public file-opening entry point used by the COBOL source preprocessing pipeline. It provides the shared types that `lexio.cc` uses to model mapped files, current lines, replacement spans, and the `cdftext` file-processing interface.

## Important APIs/Data Structures
- Utility helpers: `lexer_echo()`, `is_reference_format()`, `isquote`, and `erase_source`.
- `bytespan_t` models a mutable memory range with helpers for size tracking, string-literal state detection (`in_string`), line updates, and continuation appending.
- `filespan_t` extends `bytespan_t` with current cursor state (`cur`, `eol`, `quote`), logical line/column tracking, the special `empty_file` sentinel, location conversion via `as_location()`, and line iteration via `next_line()`.
- `span_t` is the core immutable-ish text slice abstraction used for regex captures, replacement text, duplication, trimming, newline counting, and optional end-of-line handling.
- `replace_t` packages `before`/`after` spans for active textual substitutions.
- `cdftext` exposes the high-level pipeline: `lex_open` publicly, with private helpers for format conversion, file processing, mapping, I/O, and segmentation.
- Free function `free_form_reference_format(filespan_t)` returns replacement-aware segmented output for already-mapped content.

## Control Flow
- The header itself does not execute the preprocessing pipeline, but it encodes the data flow shape:
- Raw mapped bytes are wrapped in `bytespan_t`/`filespan_t`.
- Regex matches and textual rewrite regions become `span_t`/`replace_t`.
- `cdftext` methods then orchestrate mapping, normalization, segmentation, and final file stream opening in `lexio.cc`.
- Several methods embed control assumptions directly, such as `filespan_t::next_line()` updating line numbers and `bytespan_t::update()` enforcing right-margin erasure.

## Dependencies
- Standard C/C++ facilities: algorithms, assertions, ctype/string utilities, `mmap`, `cstdio`, `std::list`, and regex or fallback regex support.
- COBOL front-end location type `YYLTYPE` from `cbldiag.h`.
- Build-time switch `USE_STD_REGEX` determines whether standard regex or the custom `dts` wrapper is used.

## Integration Points
- Shared between the preprocessing implementation and any code that needs to understand or consume the same span/location abstractions.
- `filespan_t::as_location()` connects low-level buffer positions to the diagnostic/location system used elsewhere in the front end.
- `cdftext::lex_open` is the external handoff point from the broader compiler into the lexio preprocessing subsystem.

## Risks
- These types expose raw pointers extensively; safety depends on mapped-buffer lifetime being longer than all active spans.
- `span_t::verify()` uses assertions rather than defensive error recovery, so malformed construction is a debug-time failure.
- Methods such as `bytespan_t::append()` and `filespan_t::use_nada()` encode non-obvious invariants that callers must respect to avoid corrupting line tracking or replacement boundaries.

## Test/Build Signals
- The pointer-heavy abstractions imply sanitizer/debug builds are valuable for catching misuse.
- Because location and newline accounting live in these types, regression tests should validate line/column mapping through preprocessing transformations.
- Conditional regex backend support means build coverage should include at least one configuration using the standard library backend and one using the fallback, if the project still supports both.

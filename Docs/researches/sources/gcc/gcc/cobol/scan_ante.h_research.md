# Research: sources/gcc/gcc/cobol/scan_ante.h

## Purpose

`scan_ante.h` is the support header included by the COBOL Flex lexer before rule bodies. It provides fatal-error overrides, shared scanner/parser globals, literal and numeric helpers, CDF parsing state management, file/location synchronization, keyword alias and binary-usage classification, name retyping, picture validation entry points, and refmod/name-disambiguation utilities used throughout `scan.l`.

## Important APIs/data structures

- Error and public scanner hooks:
  - `YY_FATAL_ERROR` override via `die_fatal_error(...)`.
  - `lexer_echo(...)`, `original_picture()`, `original_number(...)`.
- Numeric/literal helpers:
  - `numstr_of(...)` parses numeric-token text into `yylval.numstr`.
  - `integer_of(...)`, `null_trim(...)`, `tmpstring_append(...)`.
- CDF/scanning-state management:
  - `cdf_status_t`
  - `parsing_status_t parsing`
  - `scanner_parsing()`, `scanner_normal()`, `scanner_parsing(token, bool)`, `scanner_parsing_toggle()`, `scanner_parsing_pop()`
  - `scanner_token()`, `field_done()`, `level_needed()`, `level_found()`
- File and location tracking:
  - `enter_leave_t`
  - `input_file_status_t`
  - `input_file_status_notify()`
  - `update_location(...)`, `trim_location(...)`, `update_location_col(...)`, `reset_location()`
  - `YY_USER_ACTION`, `YY_USER_INIT`, `YY_DECL`, `YY_INPUT`
- Name/usage classification:
  - `keyword_alias_add(...)`
  - `binary_integers` map and `binary_integer_usage(...)`
  - `typed_name(...)`, `retype_name_token()`, `symbol_exists(...)`, `symbol_function_token(...)`
  - `need_nume_set(...)`
- Picture and refmod helpers:
  - `picture_t` validation machinery is declared/used here through `validate_picture()`.
  - `is_refmod(...)` performs a single-pass heuristic parse to distinguish refmod syntax from ordinary parenthesized expressions.

## Control flow

This header shapes how the generated lexer behaves before any individual rule body runs.

- Every token match passes through `YY_USER_ACTION`, which updates both parser and CDF locations.
- `parsing_status_t` maintains nested CDF execution state plus parser-selection state. Its `on()`, `normal()`, and parser-save/restore methods let the lexer decide whether matched source should be parsed, skipped, or routed to the alternate CDF parser.
- File tracking is split between lexer and parser responsibilities:
  - the lexer immediately reacts to `#FILE`/`#line` directives,
  - queues `enter_leave_t` notices in `input_file_status_t`,
  - and the parser drains those notices via `input_file_status_notify()` when computing token locations.
- Token classification runs through `typed_name(...)`, which first honors forced `NUME` state, repository functions, special names, redefined tokens, and symbol-table lookups, then reclassifies constants, datetime formats, literal fields, switches, class names, and level-88 items into specialized token kinds.
- Numeric-token handling is centralized in `numstr_of(...)`, which validates COBOL numeric/exponent rules and sets both parser and CDF semantic values.
- Refmod disambiguation is done lazily by `is_refmod(...)`, allowing `scan.l` to decide whether a matched parenthesized fragment should return `LPAREN` or plain `'('`.

## Dependencies

- Expects parser-side globals and semantic-value objects:
  - `yylloc`, `ydflloc`, `yylval`, `ydflval`, `yyparse`, `ydfparse`.
- Calls into diagnostics, runtime, and symbol infrastructure:
  - `cbl_internal_error`, `error_msg`, `dbgmsg`, `location_dump`
  - `symbol_function`, `symbol_special`, `symbol_field`, `symbol_at`, `symbols_begin/end`
  - `cbl_field_of`, `cbl_file_of`, `cbl_special_name_of`
- Uses parser-visible context from elsewhere:
  - `PROGRAM`/`current_program_index()`
  - `repository_function_tok(...)`
  - `redefined_token(...)`
  - `in_procedure_division()`
  - `date_time_fmt(...)`
- Depends on picture-validation support embedded in the same header/file region and on charmap/character macros for low-level text tests.

## Integration points

- `scan.l` is tightly coupled to these helpers; most rule actions delegate complex work here rather than implement it inline.
- Parser-side location handling in `parse_ante.h` assumes `scan_ante.h` has already maintained synchronized `yylloc`/`ydflloc` and queued file enter/leave notices correctly.
- Token reclassification in `typed_name(...)` directly affects grammar behavior in both data and procedure divisions.
- Repository and symbol-table state bridge scanner context with parser-built semantic state, making this header a major interface boundary between lexical and syntactic phases.

## Risks

- The header keeps substantial mutable global state (`parsing`, `input_file_status`, `need_nume`, `tmpstring`, original literal buffers), which makes behavior order-dependent.
- `typed_name(...)` is semantically dense and can change token class based on symbol-table content, so symbol timing bugs can manifest as lexical misclassification rather than obvious parser errors.
- Caching inside `symbol_exists(...)` is scoped by `PROGRAM` and populated lazily in Procedure Division; stale or incomplete cache assumptions could hide symbol-resolution bugs.
- Location bookkeeping is manually maintained and adjusted by `yyless`-aware helpers; off-by-one errors are possible around multiline rescans and continued literals.
- `is_refmod(...)` is deliberately heuristic. It avoids full parsing, which is pragmatic, but edge cases in quoted text or nested expressions could still misclassify.

## Test/build signals

- A correct build requires matching definitions for parser and CDF location/value structures, token enums, and symbol-table APIs.
- Focused tests should cover:
  - nested CDF parse/skip state,
  - `typed_name(...)` reclassification for constants, repository functions, `NAME88`, switches, and class names,
  - `numstr_of(...)` exponent and decimal-point validation,
  - location updates across `yyless`, continued literals, and file push/pop directives,
  - refmod detection vs plain parenthesized arithmetic.
- This header exposes many internal assertions; debug builds are likely to catch integration mistakes earlier than pure parser acceptance tests.

# Research: sources/gcc/gcc/cobol/scan.l

## Purpose

`scan.l` is the Flex lexer for the COBOL front end. It recognizes COBOL source text, compiler-directing facility (CDF) directives, picture strings, literals, COPY/REPLACE syntax, intrinsic-function names, contextual names, and file/line tracking directives, then emits parser tokens with scanner-managed semantic values and start-condition transitions.

## Important APIs/data structures

- Included dependencies show the lexer’s role as an integration hub:
  - `parse.h`, `cdf.h`, `copybook.h`, `scan_ante.h`, `lexio.h`, symbol/diagnostic headers, and libgcobol headers.
- Regex macro vocabulary:
  - Numeric forms (`dfc`, `INTEGERZ`, etc.), picture fragments, date/time formats, names, qualifiers, string forms, directives, and fixed-format helpers.
- Start conditions define context-sensitive lexing:
  - Core states include `procedure_div`, `field_state`, `field_level`, `picture`, `copy_state`, `cdf_state`, `function`, `partial_name`, `subscripts`, `numeric_state`, `quoted1`, `quoted2`, `datetime_fmt`, `exception`, and others.
- Semantic side effects rely on scanner support from `scan_ante.h`:
  - `typed_name(...)`, `validate_picture()`, `numstr_of(...)`, `repository_function_tok(...)`, `is_refmod(...)`, `input_file_status.enter/leave`, `myless`, and location helpers.

## Control flow

The lexer is strongly stateful. In the initial state it recognizes major structural markers such as divisions, sections, `PROGRAM-ID`, `FUNCTION-ID`, and broad keyword vocabulary. Certain tokens immediately push specialized states:

- Data-description flow:
  - Entering `WORKING-STORAGE SECTION`, `LOCAL-STORAGE SECTION`, or `LINKAGE SECTION` pushes `field_state`.
  - `field_state` handles level numbers, `PIC/PICTURE`, USAGE forms, VALUE clauses, literals, and contextual names.
  - `PICTURE` switches into `picture`, which tokenizes picture subcomponents and terminates on blanks or separator periods.
- Procedure-division flow:
  - `procedure_div` changes interpretation of names, conditions, `FUNCTION`, `ADDRESS OF`, section labels, reference modification, and qualified names.
  - Names followed by `IN/OF` may push `partial_name` so the scanner can tee up qualifiers and return a final `NAME` or `NAME88`.
- Literal and numeric handling:
  - `quoted1`/`quoted2` accumulate continued string literals.
  - `hex_state`, `bool_state`, `numstr_state`, and `numeric_state` parse different literal families while preserving semantic payloads.
- Intrinsic functions:
  - `FUNCTION` pushes `function`; that state maps known intrinsic spellings to dedicated tokens, handles format-sensitive intrinsics by pushing `datetime_fmt`, and falls back to user-defined function names.
- COPY/CDF flow:
  - `COPY` pushes `copy_state`, which scans names, pseudotext, replacement text, and copy modifiers.
  - CDF directives beginning with `>>` or dialect-specific `$` routes into `cdf_state`, `exception`, or `cobol_words` depending on the directive.
- File/line tracking:
  - `#FILE PUSH`, `#FILE POP`, and `#line` directives update lexer line/file state and queue notifications for the parser.

Across all states, the lexer uses longest-match rules plus targeted trailing context, `yy_push_state`, `yy_pop_state`, `myless`, and semantic-value mutation to disambiguate cases such as intrinsic names vs identifiers, level numbers vs numeric literals, and `(` as plain punctuation vs refmod opener.

## Dependencies

- Flex runtime and generated scanner API.
- Scanner support in `scan_ante.h` for almost all nontrivial semantic actions.
- Parser token definitions in `parse.h` and CDF tokens in `cdf.h`.
- Symbol table and semantic classification helpers such as `typed_name(...)`, `keyword_tok(...)`, `repository_function_tok(...)`, `symbol_file(...)`, and `symbol_function(...)`.
- Copybook and input plumbing:
  - `copybook.h`, `lexio.h`, `lexer_input(...)`, `copy_mode_start()`.
- Diagnostic and dialect helpers:
  - `error_msg`, `dbgmsg`, `dialect_ok`, `cbl_message`, `not_implemented`.

## Integration points

- The generated lexer feeds both the main COBOL parser and the CDF parser. This is visible in shared location/value updates and in token families like `CDF_IF`, `YDF_NUMBER`, and `FEATURE`.
- `scan_ante.h` is effectively part of the lexer implementation; `scan.l` depends on it for classification, state bookkeeping, and utility routines.
- `parse_ante.h` and parser actions depend on the lexer’s contextual tokenization choices, especially `NAME` vs `NAME88` vs `NUMSTR` vs intrinsic tokens.
- File-status notifications bridge scanner knowledge of `#FILE`/`#line` directives into parser-side location tracking.

## Risks

- The lexer contains extensive context-sensitive logic; changing rule ordering or start-condition transitions can silently change parsing behavior.
- Intrinsic-function knowledge is duplicated here and in `parse_util.h`, creating drift risk.
- Many rules rely on trailing context and `yyless`/`myless`; these are powerful but brittle, especially around periods, picture strings, and refmod detection.
- The scanner mixes standard COBOL, dialect extensions, CDF, and copybook syntax in one file, so regressions can cross-cut unrelated syntax areas.
- Some paths intentionally return placeholder/invalid tokens (`NO_CONDITION`, `'@'`, `NEG`) after diagnostics, so downstream recovery quality matters.

## Test/build signals

- Building this file requires a working Flex toolchain and consistent token definitions with `parse.h`/`cdf.h`.
- High-value lexer tests should exercise:
  - data-description scanning with `PICTURE`, `USAGE`, and level numbers,
  - procedure-division qualified names and refmod parsing,
  - intrinsic-function scanning after `FUNCTION`,
  - COPY/REPLACE pseudotext,
  - `>>IF/>>ELSE/>>END-IF` CDF flow,
  - file/line directive handling,
  - fixed-format debug-line handling and continued quoted literals.
- Because so much behavior is contextual, regression tests should assert token streams for representative snippets rather than only end-to-end parse success.

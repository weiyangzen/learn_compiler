# Research: sources/gcc/gcc/cobol/util.cc

## Purpose
`util.cc` is the GCC COBOL front end's large support module for parser-adjacent runtime state. It centralizes directive-stack management, source-format inference, copybook/file tracking, GCC location mapping, diagnostics emission, locale/bootstrap helpers, and a wide range of COBOL-specific utility routines used while parsing and lowering source. The file exists specifically so parsing support can use GCC internals without pulling those dependencies into the raw parser grammar layer.

## Important APIs/data structures
- `cdf_directives_t` owns push/pop state for `CALL-CONVENTION`, token dictionaries, `DEFINE` values, source format, and enabled exceptions. Its nested `cdf_stack_t<T>` stores both a current value and an explicit stack snapshot model.
- Push/pop entry points exported via `util.h` include `cdf_push*` and `cdf_pop*`; these are the public hooks used when CDF directives alter parser context.
- `source_format_t` is defined in the header but exercised here through `cobol_set_indicator_column`, `cdf_source_format()`, and `infer(...)`; it models fixed/free/reference source layout.
- File/line tracking revolves around `input_file_t`, `unique_stack`, `input_filenames`, `old_filenames`, and exported helpers `cobol_filename(...)`, `cobol_filename_restore()`, and `cobol_lineno(...)`.
- GCC source locations are maintained through `token_location`, `token_location_minus_1`, `current_token_location(...)`, `gcc_location_set(...)`, and `gcc_location_set_impl(...)`.
- Diagnostics APIs include `ydferror`, `error_msg`, `warn_msg`, `error_msg_direct`, `yyerror`, `cbl_internal_error`, `cbl_err`, `cbl_errx`, `cbl_unimplemented*`, and `dbgmsg`.
- Locale/bootstrap entry points include `cobol_set_debugging`, `cobol_parse_files`, and the global `os_locale`.
- The file also exports character wrappers `fisdigit`, `fisspace`, `ftolower`, `ftoupper`, and `fisprint` so scanner/parser code can use GCC character macros through stable helper names.

## Control flow
- Startup parsing flow enters through `cobol_parse_files(int nfile, const char **files)`, which initializes locale/codeset state and then iterates `parse_file(files[i])` for each requested COBOL input.
- CDF state changes are funneled through `cdf_directives_t`: command handlers update the current value, `cdf_push*` snapshots the active defaults, and `cdf_pop*` restores prior values back into the current defaults. This lets nested copybooks/directives inherit and then restore parser context.
- Source-file nesting flows through `cobol_filename(...)`: it resolves inode identity, updates GCC line maps with `linemap_add(..., LC_ENTER, ...)`, and pushes a unique `input_file_t`. On completion `cobol_filename_restore()` records the inode cache, pops the stack, and emits `LC_LEAVE`.
- Diagnostic emission is location-sensitive. `gcc_location_set_impl` converts lexer/parser line/column pairs into GCC `location_t` ranges; `temp_loc_t` temporarily swaps `token_location` during lookahead or alternate-location diagnostics; `error_msg`/`yyerror`/`ydferror` increment parse-error counters and route the message through GCC's diagnostic engine.
- Several routines explicitly preserve "previous line" location state in `token_location_minus_1` for debugger-visible generated code that logically belongs to the prior COBOL line.
- Fatal/internal failures eventually funnel through `cbl_internal_error`, `cbl_err`, or `cbl_errx`, which all emit fatal or ICE diagnostics via GCC infrastructure and terminate parsing.

## Dependencies
- Heavy GCC internal dependencies: `tree.h`, `fold-const.h`, `diagnostic.h`, `opts.h`, `line-map` facilities via globals like `line_table`, and GCC memory helpers such as `xmalloc`, `xstrdup`, and `xasprintf`.
- COBOL-front-end-local dependencies: `util.h`, `cbldiag.h`, `cdfval.h`, `lexio.h`, `symbols.h`, `inspect.h`, `genapi.h`, and `genutil.h`.
- `libgcobol` dependencies include exception/common definitions, I/O support, charmaps, and value-conversion headers.
- POSIX/libc services are used for locale handling, regex validation, file stat/inode lookup, `getcwd`, and signal/stdio-style debug output.
- The file assumes external parser/lexer globals and functions such as `yyparse`, `yychar`, `yylloc`, `yyin`, `ydfdebug`, `yydebug`, `parse_file`, `parse_error_inc`, and `parse_error_count`.

## Integration points
- The parser and preprocessor use the exported `util.h` surface to coordinate nested directives, file inclusion, line-number restoration, and source format.
- Diagnostic helpers are the bridge from COBOL parser locations into GCC's generic diagnostic subsystem, so user-visible parse errors, warnings, and internal errors all pass through this file.
- Copybook inclusion/cycle prevention depends on `unique_stack`, making this file part of the lexing/preprocessing control plane rather than a pure utility library.
- Source-location helpers support downstream code generation and debugger behavior by exposing current and previous `location_t` values.
- Locale initialization in `cobol_parse_files` influences encoding-sensitive parsing and character handling in the broader COBOL front end.

## Risks
- The file is highly stateful and relies on many globals (`input_filenames`, `token_location`, `cdf_directives`, parser globals). Reentrancy and parallel parsing would be unsafe without major refactoring.
- `unique_stack` prevents copybook recursion by inode identity; unusual filesystems, symlink patterns, or incomplete inode propagation could produce false positives or missed cycles.
- Diagnostic format validation is regex-based in debug builds only; release builds skip `verify_format`, so malformed format strings can slip through until runtime behavior fails elsewhere.
- The previous-line location hack (`token_location_minus_1`) is subtle and tightly coupled to debugger expectations; changes here can silently degrade stepping/debug metadata.
- The module mixes unrelated concerns: directive state, diagnostics, file tracking, locale, and COBOL semantic helpers. That breadth increases change risk and makes localized testing harder.

## Test/build signals
- The source is built as part of the GCC COBOL front end and depends on GCC internal headers, parser-generated types (`YYLTYPE`, `YDFLTYPE`), and external parser counters, so standalone compilation is not meaningful.
- Assertions (`assert`, `gcc_assert`) and debug-only validation paths indicate that non-release builds are expected to catch invariant violations such as stack underflow, location misuse, and format-string problems.
- `cobol_parse_files`, `cobol_filename*`, and diagnostic entry points are natural integration-test targets because they connect front-end parsing, include handling, and user-visible errors.
- Build sensitivity is high: this file expects GCC diagnostic APIs, line-map globals, and COBOL-specific headers to remain in sync with the parser and `libgcobol`.

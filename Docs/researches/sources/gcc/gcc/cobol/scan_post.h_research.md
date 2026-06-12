# Research: sources/gcc/gcc/cobol/scan_post.h

## Purpose
`scan_post.h` is a scanner-side support unit that sits between the flex-generated lexer and the parser entrypoints. It translates flex start-condition state into debug strings, recognizes special datetime format literals, intercepts COBOL conditional compilation directive tokens (`>>DEFINE`, `>>IF`, `>>EVALUATE`, related control tokens), and normalizes the token stream returned by `yylex()`. Its main role is preserving parser-visible token semantics while allowing a secondary CDF parser (`ydfparse`) to recurse through the same scanner.

## Important APIs and Data Structures
- `start_condition_str(int)` and `start_condition_is()` map `YY_START` numeric states to readable names for diagnostics.
- `datetime_format_of(const char[])` lazily compiles POSIX regexes for date, time, and datetime picture-like literals and returns `DATETIME_FMT`, `DATE_FMT`, `TIME_FMT`, or `0`.
- `is_cdf_token(int)`, `is_cdf_condition_token(int)`, and `valid_conditional_context(int)` classify directive tokens and enforce context rules such as `ELSE` only following `CDF_IF`.
- `run_cdf(int)` injects the triggering token into the parsing subsystem, switches parser entrypoints with `parsing.parser_save(ydfparse)`, executes `ydfparse()`, restores the main parser, and reports success/failure.
- `pending_token_t` and the file-local `pending_tokens` queue define a token/value carrier, but the visible code path only uses direct token pulls via `next_token()`.
- `prelex()` is the core interception layer: it obtains raw tokens from `lexer()`, routes directive sequences through the CDF parser, repairs scanner state, and converts residual numeric tokens into `LEVEL`, `LEVEL66`, or `LEVEL78` when field-level parsing expects them.
- `yylex()` is the public lexer wrapper used by bison: it drains parser-injected tokens, handles `NEXT SENTENCE` label injection around period tokens, suppresses tokens when conditional compilation is false, and deflects EOF while inside CDF parsing.
- `current_tokens_t::tokenset_t::tokenset_t()` includes generated token-name data from `token_names.h`, tying the scanner to generated parser token metadata.

## Control Flow
Normal token flow is `yyparse -> yylex -> prelex -> lexer`. `prelex()` is the decision point:
- If the raw token is not a conditional-directive token, it returns immediately.
- If it is a CDF token, `prelex()` enters a local `in_cdf` guard, repeatedly runs `run_cdf(token)`, and consumes the discarded lookahead from `ydfchar` or a fresh `next_token()`.
- After CDF parsing, it may pop `copy_state` or `cdf_state`, remap `NAME` to a keyword token in those states, and coerce trailing numbers into field level tokens if `level_needed()` is true.

`yylex()` adds a second layer:
- It first returns any parser-injected pending token from `parsing.pending_token()`.
- It repeatedly calls `prelex()` until `parsing.feed_a_parser()` says the token should be exposed to the active parser.
- If `next_sentence` is armed and the token is `'.'`, it postpones insertion of the implicit target label until the next lexer call.
- If EOF occurs while `parsing.in_cdf()` is true, it records logical EOF in the parsing subsystem and returns `NO_CONDITION` instead of `YYEOF` so the outer parser is not terminated prematurely.

`datetime_format_of()` is state-sensitive rather than free-standing: it only attempts regex matching when the scanner is currently in `datetime_fmt`, then pops that start condition before returning.

## Dependencies
- Flex globals and macros: `YY_START`, `yy_pop_state()`, `yy_flex_debug`, `yylval`, `yylineno`.
- Bison/CDF parser globals: `ydfparse`, `ydfchar`, `ydflval`, `yylloc`.
- Parsing coordinator object `parsing`, which provides token injection, parser save/restore, EOF tracking, conditional-compilation gating, and active-parser routing.
- Token helpers such as `keyword_str()`, `keyword_tok()`, `scanner_token()`, `level_needed()`, and `level_of()`.
- Diagnostics: `dbgmsg`, `error_msg`, `cbl_internal_error`.
- POSIX regex APIs: `regex_t`, `regcomp`, `regexec`, `regerror`.
- Control-flow helpers outside this file: `next_sentence_label(next_sentence)` and `in_procedure_division()`.

## Integration Points
- Included after scanner generation support so it can directly manipulate scanner state and token globals.
- Couples the main COBOL parser and the conditional-directive parser through the shared `parsing` facade and `ydfparse`.
- Supplies human-readable scanner-state names to debug logging, which is important when diagnosing reentrant lexer behavior.
- Influences grammar resolution by converting terminal numeric tokens into level-specific parser tokens in `field_state`.
- Uses generated token-name metadata (`token_names.h`) so downstream diagnostics and debug paths stay aligned with parser token definitions.

## Risks
- The recursive lexer/parser arrangement is stateful and fragile: incorrect restoration of parser or scanner state can leak lookahead, wrong start conditions, or EOF handling bugs.
- `datetime_format_of()` caches compiled regexes in writable statics without synchronization; this is acceptable for single-threaded compiler execution but not thread-safe.
- The level remapping logic converts level `88` to `LEVEL78` in the visible code path; if intentional it relies on downstream handling, and if not it is a regression-prone area.
- `pending_tokens` is declared but not used in the visible region, which suggests partially retired token buffering logic that could confuse maintenance.
- State popping around `copy_state`, `cdf_state`, and `datetime_fmt` assumes exact nesting discipline in the scanner; malformed transitions could desynchronize the lexer.

## Test/Build Signals
- Build signals: requires flex/bison generated interfaces, POSIX regex support, and generated `token_names.h`.
- Debug signals: `yy_flex_debug` paths emit start-condition and token-routing traces; these are the primary runtime observability hooks.
- Functional tests should cover nested and sequential CDF directives, EOF inside a directive block, datetime literal recognition in `datetime_fmt`, `NEXT SENTENCE` period handling, and field-level numeric token remapping.
- Regression-sensitive behavior includes conditional-compilation false branches, lookahead preservation through `ydfchar`, and scanner state restoration after CDF parsing.

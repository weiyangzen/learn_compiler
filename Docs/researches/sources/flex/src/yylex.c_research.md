# Research: sources/flex/src/yylex.c

## Purpose
This file wraps the generated scanner entrypoint with parser-facing token handling and optional tracing output. It converts raw scanner termination into parser section semantics and prints a readable token trace when enabled.

## Important APIs/Data Structures
- Entry point:
  - `yylex(void)`
- Shared globals:
  - `yytext`
  - `yyout`
  - `no_section3_escape`
- Parser/trace state used here:
  - `eofseen`
  - `sectnum`
  - `nmstr`
  - `yylval`
  - `env.trace`
  - `env.trace_hex`

## Control Flow
1. `yylex()` calls `flexscan()` unless EOF was already observed.
2. If the scanner reports EOF during section 1, `yylex()` synthesizes `SECTEND` and reports premature EOF to let parsing unwind in a controlled way.
3. Otherwise it returns scanner tokens directly to the parser.
4. When tracing is enabled, it prints a textual representation of each token, including readable escaping for character tokens and line numbering for rules in section 2.

## Dependencies
- Includes `ctype.h`, `flexdef.h`, and `parse.h`.
- Depends on token kinds and semantic values produced by `scan.l`.
- Feeds the parser generated from `parse.y`.

## Integration Points
- This is the glue between `flexscan()` and the parser.
- It centralizes trace-mode behavior so `scan.l` does not need to print tokens itself.

## Risks
- EOF remapping is stateful and section-dependent; mistakes here would produce confusing parser failures around truncated input.
- Trace formatting needs to stay aligned with the token set in `parse.y`; missing cases degrade debuggability.

## Test/Build Signals
- Normal parsing exercises this file on every input.
- Trace and hex-trace modes are the direct signals for its formatting logic.
- Tests for malformed or prematurely terminated scanner files are useful for the synthetic `SECTEND` path.

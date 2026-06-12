# Research: sources/coccinelle/parsing_c/includes.mli
## Purpose
Declares the include-policy and include-resolution API used by the parsing subsystem.

## Important APIs/data structures
- Exposes `include_headers_for_types`, `parsing_style`, parsing-style getters/setters, include-path refs, and operational helpers `is_header`, `should_parse`, `resolve`, and `setup_unique_search`.
- The inline comments document test-specific and policy-specific behavior, especially for local include relaxation.

## Control flow
- Interface only; intended flow is configure parsing style and include paths, then call `should_parse`/`resolve` during parsing.

## Dependencies
- Depends on `Ast_c.inc_file`.
- Uses primitive refs and string-based path values.

## Integration points
- Forms the decision layer between parser encounters of `#include` and actual recursive parsing or skipping.
- The explicit setters/getters indicate global configuration rather than per-call policy threading.

## Risks
- Global mutable settings can leak across parsing sessions.
- The interface exposes both policy and mechanism knobs, increasing chances of inconsistent caller setup.

## Test/build signals
- Clear compile-time surface with small function set.
- Real validation depends on fixtures that vary header location and desired inclusion depth.

# Research: sources/cargo/crates/cargo-test-support/src/compare.rs

## Purpose
Implements snapshot assertion policies, output normalization, wildcard matching, and redaction rules for Cargo’s integration and UI tests.

## Important APIs/Data Structures
- `assert_ui()` and `assert_e2e()` return preconfigured `snapbox::Assert` instances with Cargo-specific redactions.
- `MIN_LITERAL_REDACTIONS` and `E2E_LITERAL_REDACTIONS` map symbolic markers like `[COMPILING]`, `[ROOT]`, or `[EXE]` to platform-specific text.
- `match_contains`, `match_does_not_contain`, and `match_with_without` provide legacy substring-style assertions used by `Execs`.
- `WildStr` and `meta_cmp` implement line-level wildcard matching using the `[..]` syntax.

## Control Flow
- Assertion constructors build a `snapbox::Redactions` set, add fixed substitutions, then add regex-based redactions for elapsed times, hashes, file counts, and other nondeterministic output.
- `add_test_support_redactions` inserts dynamic values such as the current test root, root URL, host target, and optional alternate target.
- Legacy matching helpers normalize both expected and actual text through `snapbox` path/newline filters plus redaction handling, then compare line windows or filtered line sets.
- `meta_cmp` implements ordered substring matching across segments separated by `[..]`.

## Dependencies
- `crate::cross_compile::try_alternate`
- `crate::paths`
- `crate::rustc_host`
- `anyhow`
- `snapbox`
- `regex`
- `itertools`
- `url`

## Integration Points
- [src/lib.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/lib.rs) uses `assert_e2e` as the default assertion engine for `Execs`.
- Path and target redactions depend on the sandbox setup from [src/paths.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/paths.rs) and [src/cross_compile.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/cross_compile.rs).
- Snapshot behavior is driven by `snapbox` conventions and environment variables like `SNAPSHOTS`.

## Risks
- Large hard-coded redaction tables are powerful but can mask meaningful output changes if overused.
- Legacy `contains` assertions are explicitly called out as brittle and ambiguous compared to full snapshot checks.
- Regex redactions must stay aligned with Cargo output formats or tests may either fail noisily or over-redact.

## Test/Build Signals
- This module is a central test harness primitive: regressions surface broadly through snapshot mismatches across Cargo’s integration suite.
- Inline docs document supported patterns and expected environment behavior, which effectively serve as contract tests for contributors.

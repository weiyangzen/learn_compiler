# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/location-proc-macro-observer.rs

## Purpose
This fixture checks that proc-macro execution sees frontmatter-like token text as ordinary tokens, not embedded manifest syntax.

## Important APIs/Data Structures
- `//@ proc-macro: makro.rs`
- Macro invocation `makro::check!();`
- `//@ edition: 2021`.

## Control Flow
The proc macro is compiled from `auxiliary/makro.rs`, then invoked in this file. The macro’s internal assertions about `"---"` parsing act as the actual test logic.

## Dependencies
- Strongly coupled to `auxiliary/makro.rs`.
- Ignored on GCC backend per fixture metadata.

## Integration Points
- Extends frontmatter regression coverage into proc-macro token observation, beyond direct source parsing.

## Risks
- Sensitive to proc-macro backend differences and parser evolution.

## Test/Build Signals
- `//@ check-pass`.
- Success means the proc macro ran without panicking and generated no invalid syntax.

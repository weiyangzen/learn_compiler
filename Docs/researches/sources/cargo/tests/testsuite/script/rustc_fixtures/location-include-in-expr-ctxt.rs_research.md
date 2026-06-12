# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/location-include-in-expr-ctxt.rs

## Purpose
This fixture proves that expression-context `include!` expansion does not trigger frontmatter parsing on included content.

## Important APIs/Data Structures
- `const _: () = assert!(-1 == include!("auxiliary/expr.rs"));`
- `#![expect(double_negations)]`.

## Control Flow
During compilation, `include!` expands `auxiliary/expr.rs` inside an expression. The included dashes must tokenize as ordinary unary negation punctuation so the assertion remains valid.

## Dependencies
- Depends on `auxiliary/expr.rs`.
- Executed through `script/rustc.rs`.

## Integration Points
- Guards parser context sensitivity: included expression fragments must not be mistaken for top-level frontmatter.

## Risks
- Include-context parsing changes could accidentally globalize frontmatter detection.

## Test/Build Signals
- `//@ check-pass`.
- Success is represented by a passing manifest-read fixture.

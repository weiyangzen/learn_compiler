# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/auxiliary/expr.rs

## Purpose
This tiny auxiliary file is included from an expression-context frontmatter test to prove that `include!` in expr context must treat `---` as ordinary Rust tokens, not as a frontmatter opener.

## Important APIs/Data Structures
- Literal frontmatter-looking token sequence:
  - opening `---`
  - body `-`
  - closing `---`
- Final expression value `1`.

## Control Flow
There is no function-level flow. When `include!("auxiliary/expr.rs")` is expanded inside an expression assertion, rustc tokenizes this file in expression context, and the consuming test expects the token stream to evaluate successfully rather than trigger frontmatter parsing.

## Dependencies
- Consumed by `location-include-in-expr-ctxt.rs`.
- Relies on Rust’s `include!` macro semantics in expression position.

## Integration Points
- Indirectly exercised through the `script/rustc.rs` fixture harness.
- Helps guard Cargo/rustc frontmatter logic against over-eager parsing outside file-start item context.

## Risks
- Small but subtle: parser changes around tokenization or include context could reinterpret the leading dashes and invalidate the regression assumption.

## Test/Build Signals
- The paired parent fixture is marked `//@ check-pass`.
- Any parser regression would surface as a fixture failure through the generated `assert_success` path.

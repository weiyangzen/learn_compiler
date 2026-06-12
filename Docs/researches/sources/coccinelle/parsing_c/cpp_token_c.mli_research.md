# Research: sources/coccinelle/parsing_c/cpp_token_c.mli
## Purpose
Publishes the token-level macro representation and APIs for extracting and applying macro definitions.

## Important APIs/data structures
- Exposes `define_def`, parameter/body subtypes, and `parsinghack_hint`.
- Exposes `string_of_define_def`, `apply_macro_defs`, and `extract_macros`.
- The `apply_macro_defs` signature documents operational flags like `evaluate_concatop` and `inplace_when_single` and requires callers to rebuild token views afterward.

## Control flow
- Interface only, but it explicitly signals that expansion is side-effectful and can generate new tokens before existing ones.
- The documented postconditions make caller sequencing part of the contract.

## Dependencies
- Depends on `Parser_c.token`, `Token_views_c.paren_grouped`, `Common.assoc`, and `Ast_c`-derived hint/token concepts indirectly.

## Integration points
- Serves parser recovery, macro preprocessing, and macro-analysis code.
- Hint variants couple directly to parser grammar expectations.

## Risks
- Side-effect semantics are easy to misuse if callers skip the documented rebuild and virtual-position insertion passes.
- The interface exposes many knobs but little guidance on when each mode is appropriate.

## Test/build signals
- Strong compile-time contract for macro data representation.
- Runtime confidence depends on integration tests that reparse expanded token streams successfully.

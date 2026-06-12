# Research: sources/coccinelle/parsing_c/cpp_token_c.ml
## Purpose
Implements token-level macro extraction, heuristic macro classification, and in-place macro application over token-view structures, providing the parser’s main practical CPP-expansion machinery.

## Important APIs/data structures
- Core public types are `define_def`, `define_param`, `define_arg`, `define_body`, and `parsinghack_hint`.
- `apply_macro_defs` is the main expander; `extract_macros` is the main extractor; `string_of_define_def` is the main formatter.
- Key helpers include hint conversion, keyword remapping, `cpp_engine`, `macro_body_to_maybe_hint`, and `define_parse`.

## Control flow
- Extraction path strips comments, parses `#define` token sequences, builds parameter lists, remaps keyword-like parameter names/body references to identifiers, and infers optional parsing hints from macro bodies.
- Expansion path walks `Token_views_c.paren_grouped` structures recursively, matches macro invocations or plain macro identifiers, binds arguments, expands bodies, comments-out consumed source tokens, and rewrites token kinds for hint-based macros.
- Support routines handle token concatenation (`##`), keyword remapping after expansion, dynamic suppression around parse-error positions, and one-token in-place substitution optimizations.

## Dependencies
- Depends on `Common`, `Parser_c`, `Token_helpers`, `Token_views_c`, `Ast_c`, `Parsing_hacks`, and global flags (`Flag_parsing_c`, `Flag`).
- Relies on mutable token-extended records and token comments to mark consumed CPP syntax.

## Integration points
- Used by macro-analysis code for fixpoint expansion and by parser-side recovery/normalization flows for on-demand macro application.
- Hint constructors bridge into parser token kinds such as `TMacroStmt`, `TMacroIterator`, and `TMacroAttr`.

## Risks
- The implementation is intentionally heuristic and stateful; incorrect hint inference or remapping can produce parseable but wrong token streams.
- Macro application mutates token views in place, so callers must rebuild derived structures exactly as documented.
- A single lexer serving both C and CPP contexts forces many keyword-repair hacks, which are fragile around corner cases.

## Test/build signals
- The `.mli` advertises a small API but the implementation is central infrastructure, so failures surface widely in macro-heavy codebases.
- Logging wrappers, parse-error-position handling, and many compatibility branches indicate validation through corpus parsing rather than isolated deterministic unit tests.

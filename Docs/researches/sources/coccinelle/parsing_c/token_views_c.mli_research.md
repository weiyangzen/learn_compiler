# Research: sources/coccinelle/parsing_c/token_views_c.mli

## Purpose
`token_views_c.mli` defines the public grouped-token view API used for fuzzy parsing and token-context annotation.

## Important APIs/data structures
- `context`
- `token_extended`
- `paren_grouped`, `brace_grouped`, `ifdef_grouped`, `'a line_grouped`, `body_function_grouped`
- Constructors/builders: `mk_token_extended`, `rebuild_tokens_extented`, `mk_parenthised`, `mk_braceised`, `mk_ifdef`, `mk_line_parenthised`
- Traversal/extraction: `iter_token_paren`, `iter_token_brace`, `iter_token_ifdef`, `tokens_of_paren`, `tokens_of_paren_ordered`
- Mutation helpers: `set_context_tag`, `set_as_comment`, `save_as_comment`

## Control flow
- The interface has no executable control flow.
- Its grouping types show that callers can work at multiple structural levels:
  - flat enriched tokens;
  - nested paren/brace/ifdef views;
  - line-grouped paren views;
  - context-tagged brace bodies.

## Dependencies
- `Parser_c.token`
- `Token_c.cppcommentkind`

## Integration points
- Provides the contract for tokenizer/parser-adjacent phases that need mutable grouped views without depending on implementation details.
- Exposes enough structure for callers to both traverse and mutate token representations.

## Risks
- The interface leaks mutability in `token_extended`, so callers can alter shared state directly.
- Some exported types are structural and recursive, which can make compatibility changes expensive.

## Test/build signals
- Build-time signature checking is the direct signal.
- Runtime validation is indirect through fuzzy parsing and token-commenting workflows.

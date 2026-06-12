# Research: sources/coccinelle/parsing_c/token_views_c.ml

## Purpose
`token_views_c.ml` builds higher-level mutable “views” over raw parser tokens to support fuzzy parsing, CPP/comment rewriting, and context tagging without losing the ability to get back to a token stream.

## Important APIs/data structures
- `type context = InFunction | InEnum | InStruct | InInitializer | NoContext`
- `type token_extended = { mutable tok; mutable where; mutable new_tokens_before; line; col }`
- Comment conversion helpers: `set_as_comment`, `save_as_comment`
- View builders:
  - `mk_token_extended`
  - `rebuild_tokens_extented`
  - `mk_parenthised`
  - `mk_braceised`
  - `mk_ifdef`
  - `mk_line_parenthised`
- Grouped representations:
  - `paren_grouped`
  - `brace_grouped`
  - `ifdef_grouped`
  - `'a line_grouped`
  - `body_function_grouped`
- Iterators/extractors:
  - `iter_token_paren`
  - `iter_token_brace`
  - `iter_token_ifdef`
  - `tokens_of_paren`
  - `tokens_of_paren_ordered`
- Context tagging:
  - `set_context_tag`

## Control flow
- Tokens are first wrapped by `mk_token_extended`, which caches line/column information and allocates mutable context/comment fields.
- `mk_parenthised`, `mk_braceised`, and `mk_ifdef` recursively scan token lists into nested grouped structures:
  - parentheses split argument groups on commas;
  - braces form nested bodies;
  - CPP directives form branch groups spanning `#ifdef`/`#else`/`#endif`.
- The builders recover from malformed input heuristically, logging warnings when closers are missing or sync points appear unexpectedly.
- Iterator helpers traverse the nested views without flattening them.
- `tokens_of_paren_ordered` reconstructs the original ordered token stream from grouped parenthesis nodes, including re-inserting delimiters in the expected order.
- `set_context_tag` applies heuristics over brace-grouped tokens to label bodies as likely function, enum, struct, or initializer contexts.

## Dependencies
- `Common`: list utilities, logging wrappers, `Impossible`.
- `Parser_c`: raw token constructors.
- `Token_helpers` (`TH`): token classification and position helpers.
- `Token_c`: CPP comment-kind enums used when converting tokens into comments.
- `Flag_parsing_c`: parsing-verbosity flags and `if0_passing` behavior.

## Integration points
- Supports intermediate parser/fuzzy-parser phases that need structural token grouping before committing to AST transformations.
- Lets callers comment out or preserve CPP directives by mutating `token_extended.tok` into `TCommentCpp`.
- Context tags can guide later heuristics about whether a brace block belongs to a function body, enum, struct, or initializer.

## Risks
- The design intentionally uses mutation in `token_extended`, which simplifies view editing but makes ordering and aliasing assumptions important.
- Grouping is heuristic and line/column-sensitive; unusual formatting or malformed CPP mixtures can produce warning paths or partial reconstructions.
- `rebuild_tokens_extented` preserves injected `new_tokens_before` content, so callers must manage those synthetic tokens carefully.
- Several paths assume CPP directives are isolated on their own lines.

## Test/build signals
- No direct tests exist here.
- The module’s behavior is exercised indirectly by parser/fuzzy-parsing flows that depend on grouped tokens and comment conversion.
- Exhaustive token-pattern usage means parser token changes can surface quickly at compile time.

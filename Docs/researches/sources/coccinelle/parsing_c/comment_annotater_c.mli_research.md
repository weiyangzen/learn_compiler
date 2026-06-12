# Research: sources/coccinelle/parsing_c/comment_annotater_c.mli
## Purpose
Declares the comment-annotation pass that enriches parsed AST tokens with surrounding comment metadata.

## Important APIs/data structures
- Exposes `annotate_program : Parser_c.token list -> Ast_c.toplevel list -> Ast_c.toplevel list`.
- The interface comment explicitly documents that the function fills `comments_around` by side effect.

## Control flow
- No implementation here; the interface establishes a token-stream-plus-AST pass returning the AST for signature cleanliness.

## Dependencies
- Depends on `Parser_c.token`, `Ast_c.toplevel`, and implicitly the `Ast_c.comments_around` model.

## Integration points
- Sits between parsing/tokenization and consumers that want comment-aware AST tokens.
- Side-effect semantics are part of the contract and matter to callers.

## Risks
- Callers may incorrectly assume a pure transform because the return type mirrors the input AST.
- The side-effect-based API obscures mutation unless the interface comment is read carefully.

## Test/build signals
- Build signal is narrow and strong: only one function is exported.
- Behavioral validation occurs downstream where comments are expected to survive parse/unparse or matching workflows.

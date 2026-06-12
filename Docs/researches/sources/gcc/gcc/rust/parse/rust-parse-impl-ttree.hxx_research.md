# Research: sources/gcc/gcc/rust/parse/rust-parse-impl-ttree.hxx

## Purpose
This file implements token-tree parsing helpers for the templated Rust parser. Its scope is narrow: it turns the lexer stream into `AST::TokenTree` nodes, either as a single token or as a recursively nested delimiter-wrapped tree. The implementation is intended to be included indirectly by `rust-parse-impl.hxx`, not compiled standalone.

## Important APIs/Data Structures
- `Parser<ManagedTokenSource>::parse_token_tree()`: dispatches between delimited token trees, plain token leaves, and malformed closing delimiters.
- `Parser<ManagedTokenSource>::parse_delim_token_tree()`: parses a balanced token-tree group and returns `tl::expected<AST::DelimTokenTree, Parse::Error::Node>`.
- `AST::TokenTree`, `AST::DelimTokenTree`, and `AST::Token`: the AST payload types produced here.
- `const_TokenPtr`: the parser-facing token handle returned by `lexer.peek_token()`.
- `AST::DelimType`: the delimiter kind used to preserve pairing between opening and closing tokens.
- `Parse::Utils::token_id_matches_delims()`: helper from `rust-parse-utils.h` used to match closing tokens against `AST::DelimType`.

## Control Flow
`parse_token_tree()` peeks the next token and uses a token-id switch. Opening delimiters delegate to `parse_delim_token_tree()`. Unexpected closing delimiters produce two diagnostics, skip the bad token, and return `Parse::Error::Node::MALFORMED`. Any other token becomes an `AST::Token` leaf after a single skip.

`parse_delim_token_tree()` consumes the opening delimiter, maps it to `AST::DelimType`, and initializes a vector containing the opening token itself. It then loops until EOF or a matching closing delimiter, recursively calling `parse_token_tree()` for each nested child. After the loop it appends the current token as the closing token, constructs `AST::DelimTokenTree`, and finally verifies that the lexer is still positioned on the matching closing delimiter before consuming it. A mismatch becomes a diagnostic plus `MALFORMED`.

## Dependencies
- Includes `rust-parse.h`, `rust-parse-error.h`, and `expected.h`.
- Depends on parser services supplied by `Parser` in `rust-parse.h`, especially `lexer.peek_token()`, `lexer.skip_token()`, and `add_error()`.
- Depends on delimiter utilities from `sources/gcc/gcc/rust/parse/rust-parse-utils.h`.
- Produces AST nodes defined in `rust-ast.h` through the parser headers.

## Integration Points
This code is a low-level building block for macro parsing and any syntax that needs Rust token trees. The recursive structure means other parser routines can treat token trees as self-contained sub-ASTs instead of reinterpreting delimiter nesting themselves. The include comment also shows this file is not part of the public parser interface; it is an implementation shard pulled into the larger parser template.

## Risks
- The function pushes a closing-token AST node before confirming the token actually matches the opening delimiter; the returned AST is suppressed on failure, but the temporary construction path is easy to misread.
- EOF inside a delimited tree is reported as a closing-delimiter mismatch rather than a dedicated EOF-specific condition.
- Error recovery is shallow: malformed nested token trees propagate `CHILD_ERROR` or `MALFORMED` immediately, so callers must decide how to recover.
- Comments note a TODO around move usage when wrapping `AST::DelimTokenTree`, which suggests avoidable copies in a recursive path.

## Test/Build Signals
There are no tests or build rules in this file. Signals visible in-source are compile-time integration requirements: it is intentionally header-only template code, it relies on `tl::expected`, and it emits parser diagnostics instead of throwing. The opening comment explicitly warns that direct inclusion is invalid, which is a build-structure constraint worth preserving.

# Research: sources/gcc/gcc/rust/expand/rust-macro-invoc-lexer.cc

## Purpose
This file implements the lightweight lexer adapter used when reparsing macro invocation token streams. It gives the parser a mutable token source that can peek, split wrongly merged punctuation, and clone token slices for matched fragments.

## Important APIs/Data Structures
`MacroInvocLexer::peek_token` returns the current or lookahead token and synthesizes `END_OF_FILE` when the offset crosses the stream boundary. `split_current_token(TokenId, TokenId)` replaces one token with two punctuation-like tokens preserving source location. `split_current_token(std::vector<TokenPtr>)` generalizes that replacement to arbitrary token sequences. `get_token_slice` clones a half-open token interval into `AST::Token` wrappers.

## Control Flow
All operations mutate or inspect the in-memory `token_stream` vector. The split routines erase the current token at `offs` and insert replacement tokens in-place, which lets the parser recover from lexer decisions like lexing `>>` as one token inside nested generics. `get_token_slice` is used by macro matching/transcribing code to reconstruct captured source fragments for later substitution.

## Dependencies
The implementation depends only on `rust-macro-invoc-lexer.h` and token creation helpers from `rust-token.h`.

## Integration Points
This class is used as the token source for `Parser<MacroInvocLexer>` in macro rule matching, macro transcriber reparsing, eager builtin expansion scanning, and proc-macro output parsing. Its token-splitting behavior is important for parser correctness in generic-heavy fragments.

## Risks
`get_token_slice` asserts only that `end_idx` is inside the stream and then iterates `[start_idx, end_idx)`, so callers must supply sane bounds. Because the lexer mutates the token stream in place, parser offsets and repeated lookahead must stay synchronized. Synthetic EOF creation hides out-of-range access but can also mask incorrect upstream offsets.

## Test/Build Signals
This code is exercised indirectly by macro parsing tests and by parser cases involving nested generic closers. Assertion failures or malformed substituted fragments would indicate offset or token-splitting regressions.

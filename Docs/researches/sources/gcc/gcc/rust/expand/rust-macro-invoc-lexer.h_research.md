# Research: sources/gcc/gcc/rust/expand/rust-macro-invoc-lexer.h

## Purpose
This header declares the token-source abstraction that lets the normal parser consume a macro invocation’s token stream without going back through the full file lexer.

## Important APIs/Data Structures
`MacroInvocLexer` stores a current offset and a `std::vector<const_TokenPtr>` token stream. Constructors accept either a raw token-pointer vector or an AST token vector and normalize both to pointer form. The public API consists of `skip_token`, `peek_token`, `split_current_token`, `get_token_slice`, `get_filename`, and `get_offs`.

## Control Flow
The parser advances through this object with `skip_token` and `peek_token`. When parser recovery or delimiter handling requires re-tokenization, `split_current_token` rewrites the current token into one or more replacements, after which normal parser iteration continues from the same logical offset.

## Dependencies
The only direct include is `rust-ast.h`, because the class converts between stored token pointers and `AST::Token` wrappers.

## Integration Points
`Parser<MacroInvocLexer>` is the main consumer. Macro rule matching, transcriber reparsing, eager-expansion scanning, and proc-macro token-stream parsing all depend on this adapter instead of the standard file-backed lexer.

## Risks
`get_filename` is explicitly unimplemented and calls `rust_unreachable`, so any future parser code that assumes a filename-bearing token source would fail here. The API also assumes callers respect ownership and lifetime of the underlying token pointers.

## Test/Build Signals
The interface is small but central. Parser integration tests around macro invocations, nested delimiters, and fragment slicing are the practical validation points. Any accidental use of `get_filename` should fail fast in debug builds.

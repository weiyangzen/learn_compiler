# Research: sources/gcc/gcc/rust/expand/rust-token-tree-desugar.cc

## Purpose
This file performs a preprocessing rewrite on macro invocation token trees, currently limited to desugaring Rust doc comments into attribute syntax before macro matching and parsing.

## Important APIs/Data Structures
`TokenTreeDesugar::go` visits a `DelimTokenTree` and rebuilds it from the accumulated `desugared` vector. `append` has overloads for raw tokens and generic token-tree nodes. `visit(Token&)` is the only specialized visitor and recognizes `OUTER_DOC_COMMENT` and `INNER_DOC_COMMENT`.

## Control Flow
For normal tokens, the visitor clones the token unchanged. For doc comments, it emits the equivalent attribute token sequence: `#`, optional `!`, `[`, `doc`, `=`, string literal of the comment body, `]`. The rebuilt tree preserves the original delimiter kind and locus.

## Dependencies
The implementation depends on the AST token-tree visitor interface and token-construction helpers from `rust-token.h`.

## Integration Points
`MacroExpander::expand_decl_macro` runs this desugar step before trying to match macro rules, so matchers and transcribers never need to reason about raw doc-comment token IDs.

## Risks
The file intentionally handles only one desugaring class. Any future token-tree rewrites must preserve source locations and delimiter structure, or macro diagnostics and matching offsets will drift. Because it rewrites comments into several tokens, downstream code that assumes a one-to-one token count with the original stream cannot rely on that.

## Test/Build Signals
Macro tests involving doc comments inside invocations or attribute-like macro input are the practical validation points. The narrow scope makes failures visible as matcher misses or parser errors immediately after desugaring.

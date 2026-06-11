# Research: sources/bpf-next/rust/syn/gen/fold.rs

Source group: `group-004173-e5aa10372eb7`
Grouped report: `Docs/researches/groups/group-004173-e5aa10372eb7_research.md`

## `sources/bpf-next/rust/syn/gen/fold.rs`

- Purpose: generated owned-AST traversal and rewrite infrastructure for `syn`. The `Fold` trait exposes overridable hooks per node type, and the free `fold_*` functions implement the default recursive descent that rebuilds each node after folding children.
- Important symbols/configuration: `full!` is the key feature-bridging macro. Under `feature = "full"` it passes through, but under `derive && !full` it expands to `unreachable!()`, allowing shared enum codepaths while asserting unreachable variants in reduced builds. The file also suppresses several clippy warnings because the generator emits repetitive match/rebuild code.
- Core mechanics: default trait methods just delegate to matching free functions, so consumers override only the nodes they care about. Leaf customization points are `fold_ident`, `fold_lifetime`, `fold_span`, and `fold_token_stream`; by default `fold_span` and `fold_token_stream` are identity transforms, while `fold_ident` and literal folders preserve value and only rewrite spans.
- Dependencies/integration role: depends on `proc_macro2::{Ident, Span, TokenStream}`, `crate::punctuated::fold`, and the full `syn` AST type graph. This is the transformation counterpart to parsing: parsers/builders create ASTs, and `Fold` lets macros or refactoring passes produce modified owned trees in a uniform way.
- Behavior details: structural nodes recursively call sibling fold hooks on boxed children, `Vec`s are rebuilt through local `fold_vec`, and punctuated sequences go through `crate::punctuated::fold`. Token-like enums (`BinOp`, `MacroDelimiter`, `UnOp`, `RangeLimits`, mutability enums) are usually passed through unchanged, while richer nodes such as `Expr`, `Item`, `Type`, and `Pat` dispatch by variant.
- Risks: the traversal is exhaustive only for variants visible under current feature flags, so consumers must understand `derive` vs `full` coverage. `fold_token_stream` defaults to identity, meaning verbatim/macros are opaque unless explicitly overridden. Since this is generated boilerplate, behavior changes belong in the generator, not here.
- Study notes: good anchor points are `Fold` trait itself, `fold_expr`, `fold_item`, `fold_type`, and `fold_pat`, which show the traversal surface area. `fold_ident`/literal functions are also important because they reveal that span rewriting is the intended low-level customization mechanism for token-like leaves.

# Research: sources/bpftrace/src/ast/passes/types/ast_transformer.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/types/ast_transformer.cpp`
- Purpose: performs post-type-resolution AST rewrites such as tuple index lowering, tuple/record comparison lowering, constant `sizeof`/`offsetof`/`typeinfo`, bool-cast folding, and implicit pointer dereference insertion for field access.
- Important symbols: `AstTransformer`, `RunAstTransformer()`, `try_tuple_cast()`, `try_record_cast()`, `expand_macro()` after rewrites.
- Dependencies/integration: consumes `ResolvedTypes`, `MacroRegistry`, and `fold_literals` helpers; intended as a typed normalization pass before later codegen.
- Risks/study notes: tuple/record equality becomes `memcmp`/`memcmp_record` plus bool cast/inversion; field access mutates AST by injecting repeated unary `*` based on pointee depth; macro expansion is re-run after each transformed expression, so transforms can expose latent macro calls.

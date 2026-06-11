# Research: sources/bpftrace/tests/ast_matchers.h

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/ast_matchers.h`
- Purpose: header-only matcher DSL for AST-focused tests, layering GoogleTest/GoogleMock matchers over `ast::*` nodes, `ASTContext`, and parser/type helper structs.
- Key symbols: generic `PredicateMatcher`, `NodeMatcher`, `MatchWith`, `CheckField`, `CheckList`, plus a large catalog of concrete builders like `Program()`, `Probe()`, `Binop()`, `Typeof()`, `VarDeclStatement()`. It depends on node APIs such as `addError()`, variant-style `Expression`/`Statement` wrappers, and `ASTContext::diagnostics()`.
- Integration/risk/study notes: this is core test infrastructure for pass tests like literal folding and AST validation; failures are designed to annotate the real AST node’s diagnostics. Heavy template/requires usage means matcher breakage will track AST field renames or wrapper-type changes quickly, but compile errors can be noisy.

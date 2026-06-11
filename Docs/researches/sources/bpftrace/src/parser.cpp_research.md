# Research: sources/bpftrace/src/parser.cpp

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/parser.cpp`
Purpose: implements the recursive-descent front end that turns bpftrace source text into AST nodes, from shebang/C-definition/config/import ordering down to statements, types, and expressions. Important symbols: `parse_program`, `parse_block`, `parse_statement`, `parse_type_annotation`, `parse_attach_point`, `peek_binop`, `consume_layout`, `SavePoint` backtracking, and the builtin-name filter in `is_builtin`; dependencies include `ast::ASTContext`, diagnostics, `util::to_uint`, and source-location/comment tracking in `ctx_`. Integration: this is the parse pass entry (`CreateParsePass`) and also supports expression-only parsing for the C macro expander via `parse_expr()`. Risks/study notes: most complexity is in ambiguous syntax resolution and recovery (`/` predicate vs division, record vs cast vs grouping, C definition vs probe, sigiled statement vs trailing expr), so those lookahead branches are the main regression hotspots.

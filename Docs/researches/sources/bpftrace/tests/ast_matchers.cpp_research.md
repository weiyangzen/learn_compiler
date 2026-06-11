# Research: sources/bpftrace/tests/ast_matchers.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/tests/ast_matchers.cpp`
Defines `PrintTo(const ASTContext&, std::ostream*)` via the AST `Printer` pass so GTest can render ASTs in matcher failures. Integration role: test-only diagnostics quality improvement. Low risk but useful when reading failing AST-structure tests.

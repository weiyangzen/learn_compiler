# Research: sources/bpftrace/tests/collect_nodes.cpp

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/collect_nodes.cpp`
- Purpose: unit-tests the `CollectNodes<T>` AST visitor utility.
- Key symbols: synthetic AST built with `ASTContext::make_node`, then `CollectNodes<Variable>` or `CollectNodes<Binop>` traverses direct, indirect, nested, filtered, and repeated visits.
- Integration/risk/study notes: confirms traversal order and predicate filtering over AST ownership/wrapper machinery. It is a small utility test with little external dependency beyond visitor semantics.

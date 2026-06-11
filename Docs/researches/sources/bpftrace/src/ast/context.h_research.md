# Research: sources/bpftrace/src/ast/context.h

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/context.h`
Purpose: own AST nodes, canonical source text, and parser metadata. Important symbols: `ASTSource`, `MetadataIndex`, `ASTContext::make_node`, `location()`, `clone_node()`, metadata insertion/accessors, `root`, and inner `State` containing nodes/diagnostics/comment map. Dependencies/integration: central lifetime manager for all AST nodes and diagnostics; parser is friended. Risks/study notes: nodes store references into `ASTContext::State`, so moving context is carefully abstracted; raw pointers are safe only while the context lives.

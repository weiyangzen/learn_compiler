# Research: sources/bpftrace/src/ast/ast.h

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/ast.h`
Purpose: main AST type system and node definitions. Important symbols: `Node`, `VariantNode`, variant wrappers (`Expression`, `Statement`, `RootStatement`, `Iterable`), rich node classes for literals, types, calls, maps, control flow, probes, macros, imports, and `Program`; pervasive comparison/cloning support. Dependencies/integration: foundational ABI for parser, passes, diagnostics, and codegen. Risks/study notes: many nodes store raw pointers owned by `ASTContext`; equality/ordering semantics are structural and extensive, so schema changes require broad maintenance; `AssignVarStatement`/`ExprOrType` variants are subtle and worth tracing carefully.

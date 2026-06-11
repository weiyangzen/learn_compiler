# Research: sources/bpftrace/src/ast/passes/collect_nodes.h

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/collect_nodes.h`
- Purpose: small generic visitor utility for collecting all descendant nodes of a chosen AST type.
- Important symbols: `CollectNodes<NodeT>` stores matches as `std::reference_wrapper<NodeT>` and applies an optional predicate via `visit(T&, std::function<bool(const NodeT&)>)`.
- Dependencies/integration: relies only on the shared `Visitor` framework, so it is a reusable analysis helper for later passes/tests.
- Risks/study notes: `nodes_` is never cleared automatically, so repeated reuse of one collector instance accumulates prior matches; `pred_` is mutable instance state, so the helper is intentionally single-threaded and single-traversal in style.

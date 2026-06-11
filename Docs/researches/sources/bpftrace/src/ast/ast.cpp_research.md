# Research: sources/bpftrace/src/ast/ast.cpp

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/ast.cpp`
Purpose: AST helper implementations and probe/attachpoint semantics. Important symbols: `Node::addError/addWarning`, `Expression::is_literal`, `opstr(...)`, `is_comparison_op`, `AttachPoint::create_expansion_copy`, `AttachPoint::check_available`, `AttachPoint::name`, `Probe` helpers, `Program::clear_empty_probes`, `make_record()`. Dependencies/integration: central behavioral glue between parsed AST nodes and later passes/codegen, especially for probe expansion and builtin availability. Risks/study notes: `create_expansion_copy()` must be manually updated whenever `AttachPoint` gains fields; builtin availability is encoded here as probe-type policy, so semantic drift can happen if new probe types/builtins are added elsewhere.

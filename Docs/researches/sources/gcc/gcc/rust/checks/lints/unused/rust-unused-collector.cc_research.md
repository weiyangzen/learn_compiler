# Research: sources/gcc/gcc/rust/checks/lints/unused/rust-unused-collector.cc

## Purpose
Implements the fact-collection phase for HIR unused checking by recording variable uses, assignments, mutable bindings, and label uses into an `UnusedContext`.

## Important APIs/data structures
- `UnusedCollector::go(HIR::Crate&)` visits all crate items.
- `mark_path_used` and `mark_label_used` are template helpers declared in the header and used by several node visitors.
- `visit(PathInExpression)`, `visit(QualifiedPathInExpression)`, and `visit(StructExprFieldIdentifier)` mark referenced definitions as used.
- `visit(AssignmentExpr)` records assignment instances and clears the “unused mut” marker for the assigned definition.
- `visit(IdentifierPattern)` and `visit(StructPatternFieldIdent)` record bindings declared `mut`.
- `visit(BreakExpr)` and `visit(ContinueExpr)` mark referenced loop labels as used.

## Control flow
- The collector constructor caches immutable name-resolution context and mappings.
- `go` simply visits every top-level item.
- Path-shaped nodes call `mark_path_used`, which:
  - resolves the expression node id to a definition id;
  - records the definition as used;
  - removes one pending assignment record for that definition.
- Assignment handling resolves the LHS definition id, records the specific assignment HIR id, and then visits only the RHS after processing expression outer attrs.
- Mutable binding visitors do not emit warnings themselves; they just populate `UnusedContext`.
- Label visitors only act when a label is present.

## Dependencies
- HIR expressions, items, paths, and patterns.
- Immutable name-resolution context and mappings.
- `UnusedContext`.

## Integration points
- Serves as the first pass for `UnusedChecker`.
- Relies on resolution for every path-based use; unresolved nodes would break the accounting model.
- Because it removes one assignment record on read, it encodes a lightweight last-assignment-used heuristic that the second pass consumes.

## Risks
- `get_def_id` uses `.value()` on optional lookups, so unresolved nodes are fatal.
- Assignment handling assumes the LHS is resolvable by `get_def_id(expr.get_lhs())`; more complex lvalues may challenge that assumption.
- `remove_mut` semantics are slightly inverted in context naming: the collector removes a mut marker when it sees assignment use, and the checker later interprets absence as “mut used”.

## Test/build signals
- Good tests include plain reads, qualified path reads, struct field shorthand uses, assignment overwritten-before-read cases, mutable bindings never assigned again, and labeled loops with/without `break`/`continue`.

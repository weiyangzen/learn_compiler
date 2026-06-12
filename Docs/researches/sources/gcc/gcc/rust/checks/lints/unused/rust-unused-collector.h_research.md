# Research: sources/gcc/gcc/rust/checks/lints/unused/rust-unused-collector.h

## Purpose
Declares the `UnusedCollector` first-pass HIR visitor that gathers usage facts for the later unused-checker diagnostics.

## Important APIs/data structures
- `UnusedCollector : public HIR::DefaultHIRVisitor`.
- Public API: constructor taking `UnusedContext&` and `go(HIR::Crate&)`.
- State members:
  - immutable name-resolution context reference;
  - `Analysis::Mappings &mappings`;
  - `UnusedContext &unused_context`.
- Visitor overrides split by concern:
  - variable-use tracking for path expressions and shorthand fields;
  - assignment tracking;
  - mutable-binding tracking;
  - label-use tracking.
- Template helpers `get_def_id`, `mark_path_used`, and `mark_label_used` centralize resolution and context updates.

## Control flow
The declared design is a classic collector:
- visit crate nodes;
- resolve a subset of syntax forms to definition ids;
- update `UnusedContext`;
- leave final warning policy to another pass.

## Dependencies
- HIR expr/path/pattern/visitor headers.
- mapping common ids, name-resolution context, and `UnusedContext`.

## Integration points
- Tight coupling with `UnusedContext` by reference means the collector mutates caller-owned state in place.
- Designed to be invoked from `UnusedChecker::go`.

## Risks
- Template helpers assume all passed node types expose `get_mappings()`, which is convenient but informal.
- The collector API offers no partial-scope mode; callers always get a whole-crate traversal.

## Test/build signals
- This header implies tests around correct resolution-to-definition mapping across several HIR path node types.

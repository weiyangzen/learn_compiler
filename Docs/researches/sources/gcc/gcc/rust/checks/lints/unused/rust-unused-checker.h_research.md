# Research: sources/gcc/gcc/rust/checks/lints/unused/rust-unused-checker.h

## Purpose
Declares the HIR-level `UnusedChecker` warning pass that consumes `UnusedCollector` facts and emits user diagnostics.

## Important APIs/data structures
- `UnusedChecker : public HIR::DefaultHIRVisitor`.
- Public API: constructor and `go(HIR::Crate&)`.
- Private state:
  - immutable name-resolution context reference;
  - `Analysis::Mappings &mappings`;
  - `UnusedContext unused_context`.
- Visitor overrides cover the specific node kinds this pass can warn on, plus `visit_loop_label`.

## Control flow
The interface reveals a two-stage flow:
- collect facts into `unused_context`;
- revisit HIR nodes and emit warnings on targeted constructs.

## Dependencies
- HIR expression/item/pattern/generic-param headers.
- `UnusedCollector`.
- Immutable resolution context.

## Integration points
- Directly coupled to `UnusedCollector` and `UnusedContext`.
- Intended for the semantic lint pipeline after resolution.

## Risks
- Because this is a selective visitor, warning coverage depends on which node kinds are explicitly overridden.
- `unused_context` is owned by value, so all analysis state is local to one checker instance; that is clean, but callers cannot inspect it after `go` without modifying the API.

## Test/build signals
- Header structure suggests tests should verify both orchestration (`go` runs the collector first) and specific warning overrides.

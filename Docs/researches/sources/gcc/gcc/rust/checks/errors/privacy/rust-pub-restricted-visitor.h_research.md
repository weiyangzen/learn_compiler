# Research: sources/gcc/gcc/rust/checks/errors/privacy/rust-pub-restricted-visitor.h

## Purpose
This header declares the visible-item visitor that enforces Rust's `pub(restricted)` ancestry rules.

## Important APIs/Data Structures
- `PubRestrictedVisitor` inherits `HIRVisItemVisitor`.
- Public API: constructor, `go(HIR::Crate&)`, and `is_restriction_valid(...)`.
- Private state: `module_stack` plus shared `Analysis::Mappings`.

## Control Flow
- Intended traversal is module-structured, using the stack to check current ancestry context.

## Dependencies
- Depends on HIR item/expression/statement/visitor APIs and HIR mapping support.

## Integration Points
- Used by the top-level privacy resolver after visibility resolution.

## Risks
- The comments explicitly acknowledge unresolved handling for `self`/`super`.
- Because only visible items are visited, hidden nested structures are ignored by design.

## Test/Build Signals
- Build coupling is straightforward; functional verification comes from privacy tests involving restricted visibilities.

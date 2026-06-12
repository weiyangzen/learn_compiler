# Research: sources/gcc/gcc/rust/checks/errors/privacy/rust-reachability.h

## Purpose
This header declares the visitor that computes HIR item reachability for privacy analysis.

## Important APIs/Data Structures
- `ReachabilityVisitor` inherits `HIRVisItemVisitor`.
- Constructor takes a mutable `PrivacyContext` and immutable type-check context.
- Public helpers: `visit_generic_predicates(...)` and `get_reachability_level(...)`.
- Private state includes `current_level`.

## Control Flow
- The visitor is intended to be driven manually over visible crate items.
- Reachability propagates through nested items and generic bounds.

## Dependencies
- Includes privacy context plus broad HIR visitor/type-check headers.

## Integration Points
- Instantiated in `rust-privacy-check.cc`.

## Risks
- Comments explicitly question whether a fixed-point algorithm is needed.
- There is no `go` helper yet; callers must manage traversal themselves.

## Test/Build Signals
- The API shape suggests early/incomplete implementation; functional tests are needed to validate propagation rules.

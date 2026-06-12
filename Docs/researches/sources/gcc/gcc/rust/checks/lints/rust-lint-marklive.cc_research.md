# Research: sources/gcc/gcc/rust/checks/lints/rust-lint-marklive.cc

## Purpose
Implements the reachability/liveness computation used by Rust-GCC dead-code linting. Starting from crate entry points, it marks referenced functions, impl items, structs, fields, and aliases as live.

## Important APIs/data structures
- `FindEntryPoint` is a local `MarkLiveBase` subclass that seeds the analysis by collecting HIR ids of functions named `main`.
- `MarkLive::Analysis(HIR::Crate&)` is the public entry point returning the set of live `HirId`s.
- `MarkLive::go(HIR::Crate&)` performs a worklist-driven graph traversal over reachable HIR items and impl items.
- `worklist`, `liveSymbols`, and `scannedSymbols` are the key state containers.
- `mark_hir_id`, `visit_path_segment`, and `find_ref_node_id` are the main helper routines for discovering new nodes to enqueue.
- Expression/item visitors for paths, method calls, field access, type aliases, calls, match expressions, blocks, impls, and modules recursively expose references.

## Control flow
- `Analysis` first calls `FindEntryPoint::find` to build the initial worklist. Today that means `fn main` only.
- `go` pops one live symbol at a time, marks it scanned/live, then looks it up either as a top-level HIR item or as an impl item and visits it.
- `visit(PathInExpression)` has two steps:
  - iterate path segments to mark type/function path elements such as `Foo` in `Foo::bar()`;
  - resolve the full path target and mark the referred item or impl item alive.
- `visit(MethodCallExpr)` visits receiver and arguments, marks the method-name path segment, then resolves the method definition and enqueues it.
- `visit(FieldAccessExpr)` uses type context to recover the receiver ADT, locate the referenced field index, and mark that field HIR id alive.
- `visit(TypeAlias)` resolves the aliased type’s node id and marks it live.
- `mark_hir_id` deduplicates by `scannedSymbols` before pushing onto the worklist, turning the visitor callbacks into graph-edge discovery rather than immediate recursion over item definitions.

## Dependencies
- HIR full declarations, path nodes, and mappings.
- Immutable name resolution for path/method resolution.
- Type-check context for field-access analysis over ADTs and references.
- GCC option/diagnostic utilities and assertions.

## Integration points
- Feeds directly into `ScanDeadcode`, which interprets absence from the returned live set as a lint candidate.
- Depends on `Analysis::Mappings` being able to look up top-level items, impl items, associated impls, and lang-item nodes.
- Uses HIR item structure rather than GCC trees, so it belongs to the front-end semantic lint phase.

## Risks
- Entry-point detection is intentionally narrow: only functions literally named `main` seed liveness.
- The file comments note missing support for explicit-liveness attributes and foreign items.
- `visit(FieldAccessExpr)` assumes the receiver is an ADT or reference-to-ADT and asserts heavily; unusual typing states will crash.
- Some derived state duplicates `mappings` even though `MarkLiveBase` already provides one, which is easy to misread.
- Tuple-field dead-code is explicitly TODO.

## Test/build signals
- Functional tests should include `main` calling local functions, methods, associated functions, field accesses, type aliases, and impl items to ensure those become live.
- Dead-code behavior for public items, underscore-prefixed names, tuple fields, and attr-marked items is incomplete and should have expected-gap tests.
- The worklist/scanned split is a good target for regression tests against cycles and repeated references.

# Research: sources/gcc/gcc/rust/checks/lints/rust-lint-marklive.h

## Purpose
Declares the `Analysis::MarkLive` liveness engine used to compute reachable HIR symbols for dead-code linting.

## Important APIs/data structures
- `static std::set<HirId> Analysis(HIR::Crate&)` is the external one-shot API.
- `void go(HIR::Crate&)` runs the internal worklist traversal.
- Selective visitor overrides cover the expression/item forms that create liveness edges: paths, field access, tuple index, method calls, type aliases, functions, blocks, calls, impl blocks, matches, lets, modules, closures, and more.
- State members:
  - `std::vector<HirId> worklist`
  - `std::set<HirId> liveSymbols`
  - `std::set<HirId> scannedSymbols`
  - `Analysis::Mappings &mappings`
  - `const Resolver2_0::NameResolutionContext &resolver`
  - `Resolver::TypeCheckContext *tyctx`
- Helpers `mark_hir_id`, `visit_path_segment`, and `find_ref_node_id` encapsulate graph-edge discovery.

## Control flow
The interface describes a hybrid of graph traversal and recursive expression walking:
- seeds arrive through `Analysis`;
- `go` pulls from the worklist;
- visitor overrides inspect bodies of newly live items and enqueue additional referenced HIR ids.

## Dependencies
- HIR full declarations/map.
- `MarkLiveBase`.
- resolver and immutable resolution context.

## Integration points
- Consumed by `ScanDeadcode`.
- Relies on typed/resolved HIR and mappings to move from syntax references to definition ids.

## Risks
- The class redefines `mappings` even though the base class already has one.
- The API returns only a set of live ids, so callers cannot inspect why an item became live without re-running or instrumenting the traversal.

## Test/build signals
- The header implies tests around entry-point seeding, worklist reachability, and correct liveness propagation through different expression kinds.

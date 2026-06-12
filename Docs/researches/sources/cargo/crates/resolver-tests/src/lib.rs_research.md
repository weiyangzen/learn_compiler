# Research: sources/cargo/crates/resolver-tests/src/lib.rs

## Purpose
Hosts the main resolver test harness: wrappers around Cargo's resolver, SAT cross-validation helpers, pretty-printing for minimized failures, and a randomized registry generator for proptests.

## Important APIs/data structures
- Public modules: `helpers`, `sat`.
- Resolver APIs:
  - `resolve`
  - `resolve_and_validated`
  - `resolve_and_validated_raw`
  - `resolve_with_global_context`
  - `resolve_with_global_context_raw`
- Utility type `PrettyPrintRegistry(Vec<Summary>)` with custom `Debug`.
- Strategy factory `registry_strategy(max_crates, max_versions, shrinkage)`.
- Internal helper `collect_features`.

## Control flow
- `resolve` runs Cargo's resolver with a default `GlobalContext` and returns package IDs only.
- `resolve_and_validated_raw` is the critical cross-check path:
  - runs Cargo's resolver,
  - if Cargo errors but the SAT model finds a solution, it panics,
  - if Cargo succeeds, it traverses the resolve graph from the root, checks reachability and `links` uniqueness assumptions, collects activated features, and asks `SatResolver` to validate the solution.
- `resolve_with_global_context_raw` builds an in-memory `Registry` implementation (`MyRegistry`) that answers dependency queries from a provided slice of `Summary`.
- The function invokes `cargo::core::resolver::resolve`, applies minimal-version preferences if enabled, and asserts the call completes within 60 seconds.
- `registry_strategy` uses proptest combinators to synthesize likely-interesting DAG-like registries with multiple versions and realistic dependency ranges.

## Dependencies
- Cargo internals: resolver APIs, `Resolve`, `Registry`, `IndexSummary`, `QueryKind`, `GlobalContext`, version preference machinery.
- Internal: helper constructors and `sat::SatResolver`.
- External: `proptest`.
- Std: `RefCell`, `HashSet`, `BTreeMap`, timing and formatting utilities.

## Integration points
- Central support library for all `resolver-tests/tests/*`.
- `PrettyPrintRegistry` output is designed for minimized proptest failures and developer debugging.
- `registry_strategy` feeds `tests/proptests.rs`.

## Risks
- The custom `MyRegistry` query behavior is simplified and can diverge from production source behavior outside the modeled subset.
- The SAT validator intentionally omits some real resolver behaviors, so tests must understand mismatch cases.
- The 60-second assertion is a hard timeout that can produce environment-sensitive failures if performance regresses badly.

## Test/build signals
- Inline meta-tests validate pretty-print output quality and that the proptest generator yields sufficiently deep and multi-version graphs.
- The rest of the crate's integration suite depends on these entrypoints.

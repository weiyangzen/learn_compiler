# Research: sources/cargo/crates/resolver-tests/tests/proptests.rs

## Purpose
Defines property-based tests that fuzz Cargo's resolver with randomized registries and compare broad behavioral invariants across normal, minimal-version, and modified-index scenarios.

## Important APIs/data structures
- One `proptest!` block with custom `ProptestConfig`.
- Tested invariants:
  - `prop_passes_validation`
  - `prop_minimum_version_errors_the_same`
  - `prop_direct_minimum_version_error_implications`
  - `prop_removing_a_dep_cant_break`
  - `prop_limited_independence_of_irrelevant_alternatives`
- Uses `PrettyPrintRegistry`, `registry_strategy`, `SatResolver`, `GlobalContext`.

## Control flow
- Proptest configuration disables shrinking on CI or non-terminal stderr to fail faster, while keeping full shrinking locally.
- Each property generates a registry through `registry_strategy`, then inspects a limited set of the "most complicated" packages by iterating the tail of the generated list.
- Properties compare:
  - Cargo resolver vs SAT validator,
  - regular vs `-Z minimal-versions`,
  - regular vs `-Z direct-minimal-versions`,
  - original registries vs versions with dependencies removed or unused packages unpublished.

## Dependencies
- Internal crate APIs and helpers.
- External: `proptest`, `cargo_util::is_ci`.
- Std terminal detection via `IsTerminal`.

## Integration points
- Serves as the broadest search-based regression layer for resolver behavior.
- Connects the random-registry generator in `src/lib.rs` with the SAT model in `src/sat.rs`.

## Risks
- Comments note historical flakiness surfaces: these tests may reveal long-latent bugs and are expensive to minimize.
- Properties intentionally sample only a subset of generated crates, so coverage is probabilistic.
- CI/local shrinking behavior differs by design.

## Test/build signals
- This file is itself a major test signal: failures indicate invariant breaks rather than single fixture regressions.

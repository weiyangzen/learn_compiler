# Research: sources/cargo/tests/testsuite/unit_graph.rs

## Purpose
This file validates Cargo's unstable `--unit-graph` output. It checks both the gating behavior on stable Cargo and the structure of the emitted JSON graph for a small dependency/feature graph.

## Important APIs/Data Structures
- `Package::new(...).dep(...).feature(...).publish()`: builds a registry dependency chain with feature propagation across crates `a -> b -> c`.
- `project()`: creates the root crate depending on `a`.
- `Project::cargo(...)` with `.masquerade_as_nightly_cargo(&["unit-graph"])`: enables the unstable feature for the positive test.
- The JSON payload under test contains:
  - `roots`: indexes of root compilation units,
  - `units`: each unit's dependencies, features, mode, `pkg_id`, `platform`, profile, and target metadata.

## Control Flow
1. `gated()` runs `cargo build --unit-graph` on stable and asserts Cargo rejects it with the unstable-feature message.
2. `simple()` publishes three registry packages with chained dependencies and features, builds a root project, then runs:
   - `cargo build --features a/feata --unit-graph -Zunstable-options`
   - masquerading as nightly with `unit-graph` enabled.
3. The positive test asserts the JSON structure includes:
   - one root unit for the path dependency,
   - feature activation cascading from `a/feata` to `b/featb` to `c/featc`,
   - unit-level profile and target metadata for each crate.

## Dependencies
- `crate::prelude::*`
- `cargo_test_support::project`
- `cargo_test_support::registry::Package`
- `cargo_test_support::str`

## Integration Points
- Covers Cargo CLI feature gating for unstable options.
- Validates serialization of Cargo's internal compilation-unit graph into a machine-readable JSON contract.
- Connects feature resolution with unit-graph generation, ensuring dependency edges and activated features are preserved.

## Risks
- The JSON snapshot is detailed and therefore brittle to schema expansion or formatting changes.
- Only one nontrivial graph shape is tested, so edge cases like platform-specific dependencies or multiple target kinds are not covered here.
- Because the feature is unstable, the test is particularly exposed to intentional schema churn.

## Test/Build Signals
- The stable-gating error is an explicit signal that channel enforcement is working.
- The positive JSON assertion is a strong signal for:
  - unit ordering by index,
  - dependency-edge metadata,
  - feature propagation,
  - inclusion of target and profile fields expected by downstream tooling.

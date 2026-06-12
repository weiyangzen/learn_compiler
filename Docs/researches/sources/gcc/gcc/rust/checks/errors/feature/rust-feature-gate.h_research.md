# Research: sources/gcc/gcc/rust/checks/errors/feature/rust-feature-gate.h

## Purpose
This header declares the AST visitor that enforces language and library feature gates.

## Important APIs/Data Structures
- `FeatureGate` stores a reference to `Features::CrateFeatures`.
- Public API: `check(AST::Crate&)` and an overridden `visit(AST::Crate&)`.
- Visitor overrides target the specific syntactic forms currently gated.
- `defined_lib_features` caches stability metadata seen while traversing library code.

## Control Flow
- The intended flow is: collect crate features, construct `FeatureGate`, call `check`, then let the visitor walk the crate.

## Dependencies
- Depends on AST visitor APIs and `rust-feature-collector.h`.

## Integration Points
- Sits immediately after feature collection in the compiler pipeline.
- Private helpers centralize repeated attribute checks and diagnostics.

## Risks
- Any new unstable syntax requires a new visitor hook here and matching implementation in the `.cc`.
- Library-feature discovery state is mutable and traversal-order dependent.

## Test/Build Signals
- Missing overrides for newly gated AST nodes will show up as build-time or regression-test failures rather than local assertions.

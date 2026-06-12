# Research: sources/gcc/gcc/rust/checks/errors/feature/rust-feature-collector.h

## Purpose
This header declares the AST visitor that gathers enabled crate features prior to running the actual feature gate.

## Important APIs/Data Structures
- `CrateFeatures` stores `crate_id`, `valid_lang_features`, and `valid_lib_features`.
- `FeatureCollector` exposes `collect(AST::Crate&)`.
- Private helpers split parsing between token-tree and meta-item forms of attribute input.

## Control Flow
- A collector instance owns one mutable `features` accumulator and fills it during `collect`.
- Only crate-level attribute visitation is intended.

## Dependencies
- Depends on `rust-feature.h` for `Feature::Name` and `rust-ast-visitor.h` for traversal.

## Integration Points
- The returned `CrateFeatures` object is passed into `FeatureGate`.
- Library feature entries include source locations so later diagnostics can point to the original `#![feature(...)]` use.

## Risks
- The structure conflates unknown language features with possible library features until later validation.
- State is mutable across `collect` invocations and must be reset correctly each time.

## Test/Build Signals
- Interface-level build compatibility with AST attribute classes is the main static signal.
- Runtime verification comes from feature-gating test cases.

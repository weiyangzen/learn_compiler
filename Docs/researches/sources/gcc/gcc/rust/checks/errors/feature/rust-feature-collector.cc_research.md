# Research: sources/gcc/gcc/rust/checks/errors/feature/rust-feature-collector.cc

## Purpose
This implementation extracts crate-level `#![feature(...)]` declarations from the AST and records them as enabled language or library features for later gating.

## Important APIs/Data Structures
- `FeatureCollector::collect(AST::Crate&)` resets collector state and returns a `CrateFeatures` value.
- `is_feature_attribute` and `is_valid_feature_attribute` are local helpers for filtering crate inner attributes.
- `add_features_from_token_tree` and `add_features_from_meta_item_container` parse attribute payloads.

## Control Flow
- `collect` clears prior state, records the crate node ID, then visits the crate.
- `visit(AST::Crate&)` scans only `crate.inner_attrs`.
- `identify_feature` checks for the `feature` attribute, validates that it is non-empty, then dispatches based on whether the input is a token tree or meta-item container.
- Each listed feature name is classified with `Feature::as_name`; known names enter `valid_lang_features`, unknown ones become library-feature candidates in `valid_lib_features`.

## Dependencies
- Depends on `rust-feature-collector.h` and `rust-attribute-values.h`.
- Uses AST attribute parsing support such as `parse_to_meta_item()`.

## Integration Points
- `FeatureGate` consumes the resulting `CrateFeatures`.
- Library features collected here are later checked against `#[stable]`/`#[unstable]` declarations encountered during AST traversal.

## Risks
- Duplicate feature declarations are explicitly marked TODO.
- The collector only scans crate inner attributes, matching Rust feature syntax, but that also means misplaced outer uses are not normalized here.
- Unknown feature names are deferred as potential library features, so true typos are only diagnosed later.

## Test/Build Signals
- Malformed empty `#![feature]` attributes emit `E0556`.
- Behavioral coverage is expected from feature-gating tests that compare enabled features against later gate decisions.

# Research: sources/cmake/Source/cmExperimental.cxx

## Purpose
Implements lookup and activation logic for CMake experimental features. It is the gatekeeper for opt-in features whose activation requires an exact UUID-valued cache or variable setting.

## Important APIs/data structures
- `LookupTable[]` is the authoritative static table of `FeatureData`.
- `FeatureData` entries bind a feature name, UUID, variable name, description, try-compile forwarding metadata, and activation policy.
- Public APIs: `DataForFeature`, `FeatureByName`, and `HasSupportEnabled`.

## Control flow
- `DataForFeature` indexes the static table after asserting the sentinel is not requested.
- `FeatureByName` performs a linear scan over the table and returns an optional enum.
- `HasSupportEnabled` checks the feature variable, compares it to the UUID, asks the global generator whether to warn, and emits either an experimental notice or an incorrect-value diagnostic.

## Dependencies
- Uses `cmMakefile` for variable reads and diagnostic emission.
- Uses `cmGlobalGenerator::ShouldWarnExperimental` to avoid repeated noisy warnings.
- Relies on `cmStringAlgorithms` and `cmValue` helpers for string formatting and optional values.

## Integration points
- Called by commands such as `cmExportCommand` to decide whether experimental sub-features are even recognized.
- The `FeatureData` table also provides metadata that other code can use for documentation or try-compile propagation decisions.

## Risks
- UUID strings must stay synchronized with documentation and tests; stale UUIDs intentionally disable features.
- `FeatureByName` is linear and table-driven, which is fine at this scale but easy to overlook if the table grows.

## Test/build signals
- `static_assert` ties the table size to the enum sentinel, catching feature-list drift at compile time.
- Diagnostic branches for correct and incorrect UUIDs are strong regression-test targets.

# Research: sources/cmake/Source/cmExperimental.h

## Purpose
Declares the experimental-feature registry API. It defines the feature enum, per-feature metadata layout, and the public queries used by command implementations to gate unstable functionality.

## Important APIs/data structures
- `enum class Feature` lists the currently known experimental switches.
- `enum class TryCompileCondition` records forwarding rules for try-compile contexts.
- `struct FeatureData` stores name, UUID, controlling variable, description, try-compile variables, and forwarding policy.
- Static methods: `DataForFeature`, `FeatureByName`, `HasSupportEnabled`.

## Control flow
- The header itself contains only declarations; runtime lookup and warning behavior are implemented in the `.cxx`.
- The sentinel enum value signals table size expectations to the implementation.

## Dependencies
- Uses `std::string`, `std::vector`, and `cm::optional`.
- Forward-declares `cmMakefile` because the activation query depends on makefile state without exposing full internals here.

## Integration points
- Feature gates in commands, generators, and try-compile forwarding logic depend on this API.
- The metadata structure is rich enough to feed both runtime diagnostics and developer-facing documentation.

## Risks
- Enum additions require synchronized implementation-table updates.
- The API encodes exact feature names and variable names; renames have compatibility impact.

## Test/build signals
- The enum and metadata layout provide a clear compile-time contract for feature-table validation.
- Consumers should be tested against both enabled and disabled states because the API drives command surface area.

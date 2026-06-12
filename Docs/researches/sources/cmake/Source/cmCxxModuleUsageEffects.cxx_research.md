# Research: sources/cmake/Source/cmCxxModuleUsageEffects.cxx

## Purpose
Captures a compact subset of target usage requirements needed when C++ module consumers inherit effects from another target. In current form it hashes the source generator target name and preserves compile features.

## Important APIs/Data Structures
The class constructor takes a `cmGeneratorTarget const*`, `ApplyToTarget` appends stored compile features to another `cmTarget`, and `GetHash` returns the precomputed SHA3-512 digest. Internal state is just `Hash` plus a vector of backtraced compile-feature entries.

## Control Flow
Construction hashes the generator target name and copies each compile feature entry from the underlying logical target. `ApplyToTarget` later replays those features onto a receiving target using property append semantics that preserve backtraces.

## Dependencies
Depends on `cmGeneratorTarget`, `cmTarget`, and `cmCryptoHash`. It also relies on the target model exposing compile-feature entries with preserved listfile backtraces.

## Integration Points
This is a helper for module-related propagation logic where usage effects must be cached and then applied to derived targets or generated consumption stubs. The hash likely serves as a stable identity for effect sets.

## Risks
The effect model is intentionally narrow; if module usage eventually needs compile options, definitions, or include directories, this file will under-represent the required state. Hashing only the target name also assumes names are sufficient identity within the intended scope.

## Test/Build Signals
Behavior is easy to validate with property-append tests and stable-hash expectations for known target names. The limited surface means regressions are more likely semantic omissions than algorithmic failures.

# Research: sources/cmake/Source/cmCxxModuleUsageEffects.h

## Purpose
Declares a small value object that stores usage effects relevant to C++ module consumers. It provides a way to snapshot and later replay selected target properties.

## Important APIs/Data Structures
`cmCxxModuleUsageEffects` stores a `Hash` string and backtraced `CompileFeatures`. Public APIs are the constructor, `ApplyToTarget`, and `GetHash`.

## Control Flow
Callers construct an instance from a generator target, then optionally apply the captured effects to another `cmTarget`. The class is otherwise immutable from the outside.

## Dependencies
Depends on `cmListFileCache` for `BT<std::string>`, and forward-declares `cmGeneratorTarget` and `cmTarget`. The implementation provides hashing and property replay.

## Integration Points
Used by module-aware generation code that needs to carry usage requirements across target boundaries or cache them for later application. It is a narrow adapter rather than a full dependency model.

## Risks
The header's name suggests broader behavior than the current stored state provides, which can invite incorrect assumptions. Any future broadening of captured effects changes the meaning and likely the compatibility of the hash.

## Test/Build Signals
API-level changes would be visible at compile time. Behavioral assurance depends on integration tests around module consumption rather than anything encoded directly here.

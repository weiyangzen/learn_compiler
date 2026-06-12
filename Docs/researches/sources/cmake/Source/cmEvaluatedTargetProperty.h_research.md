# Research: sources/cmake/Source/cmEvaluatedTargetProperty.h

## Purpose
Declares the structures and helper functions used to evaluate target property entries and collect transitive interface-property values.

## Important APIs/Data Structures
- `cm::EvaluatedTargetPropertyEntry`.
- `EvaluateTargetPropertyEntry` and `EvaluateTargetPropertyEntries`.
- `cm::EvaluatedTargetPropertyEntries` with `HadContextSensitiveCondition`.
- `IncludeRuntimeInterface` enum with `Yes`/`No`.
- `AddInterfaceEntries` and `AddInterfaceFileSetsEntries`.

## Control Flow
The API distinguishes direct property-entry evaluation from transitive interface aggregation. The runtime-interface enum documents a specific control-flow escape hatch to avoid circular dependency computation.

## Dependencies
Depends on `cmGeneratorTarget.h`, `cmListFileCache.h`, `cm::string_view`, and forward declarations for generator-expression and link-related types.

## Integration Points
This header is part of the generator-expression and transitive target-property machinery used when constructing compile and link usage requirements.

## Risks
The comments describe a delicate cycle in language runtime computation, making this API semantically important beyond its surface signatures. Callers must choose the `IncludeRuntimeInterface` mode intentionally.

## Test/Build Signals
Tests should validate both direct evaluation and interface aggregation semantics, especially around runtime-interface exclusion.

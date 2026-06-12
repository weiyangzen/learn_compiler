# Research: sources/cmake/Source/cmLinkItem.h

## Purpose
Declares the core data structures used to represent direct and transitive link dependencies, link interfaces, and cached link implementations.

## Important APIs/Data Structures
- `cmLinkItem` stores either a raw item string or a `cmGeneratorTarget const*`, plus feature, object-source, cross-config, interface-direct origin, and backtrace.
- `cmLinkImplementationLibraries` and `cmLinkInterfaceLibraries` separate direct libraries/objects from interface libraries/objects and track context sensitivity.
- `cmLinkInterface` and `cmLinkImplementation` extend those bases with runtime language libraries and link-language sensitivity.
- `cmOptionalLinkInterface`, `cmOptionalLinkImplementation`, `cmHeadToLinkInterfaceMap`, and `ComputeLinkType(...)` support caching and config-sensitive policy.

## Control Flow
This header is data-model heavy. The structures are filled by generator-target link analysis and later consumed by graph visitors and link-line computers.

## Dependencies
Depends on `cmListFileCache.h`, `cmSystemTools.h`, `cmTargetLinkLibraryType.h`, `cm::optional`, and forward-declares `cmGeneratorTarget` and `cmSourceFile`.

## Integration Points
It is foundational to the link subsystem. Many higher-level algorithms depend on the exact separation between implementation libraries, interface libraries, objects, and per-language runtime libraries.

## Risks
Several structs expose mutable vectors and flags directly, so invariants live in producer code rather than the type system. Config-sensitive and head-sensitive condition flags are easy to ignore incorrectly.

## Test/Build Signals
Tests should validate debug/optimized link-type selection, object-library representation, feature parsing, and cache-state flags on optional implementations/interfaces.

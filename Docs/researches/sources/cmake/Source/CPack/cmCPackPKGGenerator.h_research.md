# Research: sources/cmake/Source/CPack/cmCPackPKGGenerator.h

## Purpose
Declares the shared Apple PKG generator base that encapsulates distribution XML, resource, and component-choice behavior for macOS package installers.

## Important APIs/Data Structures
- Inherits from `cmCPackGenerator`.
- Overrides `SupportsComponentInstallation()`, `InitializeInternal()`, and `GetOutputPostfix()`.
- Declares resource helpers: `CopyCreateResourceFile`, `CopyResourcePlistFile`, `CopyInstallScript`.
- Declares package/distribution helpers: `GetPackageName`, `WriteDistributionFile`, `CreateChoiceOutline`, overloaded `CreateChoice`, `CreateBackground`, `CreateDomains`.
- Declares recursive dependency helpers: `AddDependencyAttributes`, `AddReverseDependencyAttributes`.
- Data member `cmCPackComponent PostFlightComponent`.

## Control Flow
The interface suggests a layered design: subclasses initialize/package, while this class supplies reusable XML and resource-generation helpers. The split between outline creation, choice creation, background generation, and dependency attributes mirrors the structure of Apple distribution XML documents.

## Dependencies
- Base CPack generator contract.
- Component/group types and XML writer support.
- STL set/string/stream types for recursive dependency traversal and XML assembly.

## Integration Points
- Acts as the immediate base class for `cmCPackProductBuildGenerator`.
- The protected helper surface is designed for subclass orchestration rather than external callers.
- `GetOutputPostfix()` fixing `"darwin"` is part of the shared filename convention for Apple package generators.

## Risks
- The large protected API means subclass correctness depends on understanding several loosely coupled helper methods.
- `PostFlightComponent` introduces hidden shared state across helper calls.
- Any changes to Apple distribution XML conventions require coordinated updates across multiple helpers and subclasses.

## Test/Build Signals
Header-level validation comes from successful subclass compilation and correct Apple package generation. Tests should cover resource validation, choice/dependency XML generation, and the Darwin postfix/ component-install capability exposed here.

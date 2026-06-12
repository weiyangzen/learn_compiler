# Research: sources/cmake/Source/cmGlobalVisualStudioGenerator.h

## Purpose
Declares the shared base class for all Visual Studio global generators. The header centralizes platform identity, solution generation, deployment hooks, make-program discovery, Visual Studio macro integration, GUID handling, and common Visual Studio capability flags.

## Important APIs/Data Structures
- `cmGlobalVisualStudioGenerator : public cmGlobalGenerator` is the common superclass.
- `VSVersion` aliases `cm::VS::Version`, and `GetVersion`/`SetVersion` manage generator-version identity.
- `EnableLanguage(...)`, `SetGeneratorPlatform(...)`, `GetPlatformName()`, and `InitializePlatform(...)` define baseline platform setup.
- `ConfigureCMakeVisualStudioMacros`, `GetUserMacrosDirectory`, and `GetUserMacrosRegKeyBase` support IDE macro registration.
- `GetDebuggerWorkingDirectory(...)` and `CallVisualStudioMacro(...)` expose IDE-specific runtime behaviors.
- `TargetIsFortranOnly`, `IsInSolution`, `IsDepInSolution`, `ExpandCFGIntDir`, `ComputeTargetObjectDirectory`, `AddSymbolExportCommand`, `Open(...)`, and `GetGUID(...)` are major shared service APIs.
- `TargetSet`, `TargetCompare`, and `OrderedTargetDependSet` define solution-ordering helpers.
- `NeedsDeploy(...)` and `TargetSystemSupportsDeployment()` are pure virtual hooks that subclasses must implement.
- `CreateSolution(...)`, `CreateSolutionFolder(...)`, `Generate()`, and `GenerateSolution(...)` are the main solution-generation primitives.

## Control Flow
The header indicates a generation pipeline where subclasses first establish platform/toolset state, then reuse shared logic to build solution models and write output. Solution inclusion, deployment, startup project choice, object-directory computation, and IDE macro actions all route through this base class.

## Dependencies
- Inherits from `cmGlobalGenerator`.
- Uses `cmVSSolution`, `cmVSVersion`, `cmTargetDepend`, `cmValue`, and Windows codecvt settings.
- Forward-declares most heavy collaborators, keeping the header relatively stable despite a large implementation surface.

## Integration Points
- Subclasses must provide a concrete VS make program and deployment semantics through `GetVSMakeProgram`, `NeedsDeploy`, and `TargetSystemSupportsDeployment`.
- The header formalizes the contract consumed by older VS7/VS8 generators and newer versioned generators alike.
- Solution creation APIs integrate with target metadata and target-dependency sets collected elsewhere in the CMake generator graph.

## Risks
- The class is broad and cross-cutting, so virtual-surface changes affect all Visual Studio generators.
- Abstract deployment hooks push correctness into subclasses; inconsistent implementations can produce solution-level deploy mismatches.
- Several helper methods encode Visual Studio-specific conventions that may need careful version gating in subclasses.

## Test/Build Signals
- Compile signal: every Visual Studio generator subclass in this subset depends on this header’s abstract interface and helper declarations.
- Capability signal: `IsMultiConfig()` and `IsIncludeExternalMSProjectSupported()` are fixed true, indicating shared solution semantics.
- Encoding signal: generated makefile encoding defaults to ANSI at this layer unless a subclass changes file-specific encoding behavior elsewhere.

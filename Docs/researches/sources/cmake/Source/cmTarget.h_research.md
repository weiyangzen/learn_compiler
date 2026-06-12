# Research: sources/cmake/Source/cmTarget.h

## Purpose
Declares `cmTarget`, CMake's core configure-time representation of a target. The interface exposes property mutation, link/source/include bookkeeping, imported-target lookup, file-set management, install metadata, and policy inspection.

## Important APIs/Data Structures
Key enums are `Visibility`, `Origin`, `PerConfig`, `TLLSignature`, and `ImportArtifactMissingOk`. Important public methods include property APIs (`SetProperty`, `AppendProperty`, `GetProperty`), usage-requirement insertion helpers (`InsertInclude`, `InsertCompileOption`, `InsertLinkOption`, etc.), link handling (`AddLinkLibrary`, `GetOriginalLinkLibraries`), source/file-set management (`AddSource`, `GetOrCreateFileSet`), imported lookup (`ImportedGetFullPath`, `GetMappedConfig`), and target classification methods like `IsImported`, `CanCompileSources`, and `IsExecutableWithExports`.

## Control Flow
The header shows `cmTarget` as a façade over a private `cmTargetInternals` implementation. Callers mutate through high-level methods, while generators and commands query normalized state through range-returning accessors such as `GetCompileOptionsEntries` and `GetLinkInterfaceEntries`.

## Dependencies
It depends on state/policy types, backtrace wrappers, `cmValue`, `cmStringRange`, and forward declarations for makefile, generator, install, source, and file-set types.

## Integration Points
Every target property command in this subset includes this header. Generator-side code depends on its accessors to emit buildsystem fragments, and imported/export code uses the file-set and install methods.

## Risks
The interface surface is broad and couples many subsystems. Signature or semantic changes here can ripple through command parsing, property computation, generator emission, and imported-target compatibility.

## Test/Build Signals
This header is a compile-time hub: successful inclusion across command and generator code is a primary build signal. Runtime validation is deferred to the implementation, but the API shape indicates the test surface that command-level tests would exercise.

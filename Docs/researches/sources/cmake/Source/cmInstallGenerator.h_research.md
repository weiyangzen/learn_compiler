# Research: sources/cmake/Source/cmInstallGenerator.h

## Purpose
Declares the abstract base class for install script generators.

## Important APIs/Data Structures
- Inherits from `cmScriptGenerator`.
- Defines `MessageLevel` (`Default`, `Always`, `Lazy`, `Never`).
- Core public API includes `HaveInstall`, `CheckCMP0082`, `AddInstallRule`, `ConvertToAbsoluteDestination`, `CheckAbsoluteDestination`, `InstallsForConfig`, `SelectMessageLevel`, `CaptureContext`, `GetComponent`, `GetExcludeFromAll`, `GetAllComponentsFlag`, `GetBacktrace`, and `GetDestDirPath`.
- Protected helpers: `GenerateScript`, `CreateComponentTest`, and `AddTweak`.
- Shared state: `Destination`, `Component`, `Message`, `ExcludeFromAll`, `AllComponents`, and `Context`.

## Control Flow
The header shows a base-class template method design: derived classes override lower-level script hooks from `cmScriptGenerator`, while this class manages common install concerns like components, diagnostics, and file-install statement emission.

## Dependencies
Depends on `cmDiagnosticContext`, `cmInstallType`, `cmScriptGenerator`, and standard functional/string/vector facilities.

## Integration Points
Superclass for all concrete install generators in this subset, making it the core contract that binds parser output to generated install scripts.

## Risks
This contract is broad and inherited widely. Changes to message levels, context handling, or install-rule emission APIs have system-wide effects.

## Test/Build Signals
Compile-time signal is high because many subclasses depend on it. Functional signal comes from every install-related test that ultimately uses the base class behavior.

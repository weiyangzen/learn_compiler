# Research: sources/cmake/Source/cmInstallSubdirectoryGenerator.h

## Purpose
Declares the install generator used to splice subdirectory install scripts into the parent install script.

## Important APIs/Data Structures
- Constructor binds the child `cmMakefile`, binary directory, and backtrace.
- `HaveInstall()`, `CheckCMP0082(...)`, `Compute(...)`, and `GenerateScript(...)` define the class's lifecycle and policy coordination.
- Stored state is `Makefile`, `BinaryDirectory`, and `LocalGenerator`.

## Control Flow
The class participates in both install presence detection and script emission. `HaveInstall` answers whether the child contributes install rules, while `GenerateScript` is the script-emission step used by the base class.

## Dependencies
Depends on `cmInstallGenerator` and forward-declares `cmListFileBacktrace`, `cmLocalGenerator`, and `cmMakefile`.

## Integration Points
It sits between a directory-level `cmMakefile` and the global install generation pipeline, making subdirectory inclusion a first-class install generator instead of ad hoc text emission.

## Risks
Raw pointers again imply external ownership. The header alone does not reveal the policy split, so consumers need implementation knowledge when reasoning about old/new behavior.

## Test/Build Signals
Coverage should observe the class in both detection and generation roles, especially for `CMP0082`.

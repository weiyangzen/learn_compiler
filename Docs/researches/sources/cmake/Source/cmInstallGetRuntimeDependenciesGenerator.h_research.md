# Research: sources/cmake/Source/cmInstallGetRuntimeDependenciesGenerator.h

## Purpose
Declares the install generator that wraps `file(GET_RUNTIME_DEPENDENCIES ...)` emission.

## Important APIs/Data Structures
- Inherits from `cmInstallGenerator`.
- Constructor accepts a runtime dependency set, directory/filter lists, component names, install-RPATH flags, dependency-variable names, configuration list, message level, exclusion flag, backtrace, and `CMP0207` status.
- Private state stores all those filters plus the resolved `LocalGenerator`.

## Control Flow
The header shows that this generator overrides `GenerateScript` as well as `GenerateScriptForConfig`, unlike simpler generators that rely entirely on the base component wrapper.

## Dependencies
Depends on `cmInstallGenerator`, `cmPolicies`, and forward declarations for `cmListFileBacktrace`, `cmLocalGenerator`, and `cmInstallRuntimeDependencySet`.

## Integration Points
Linked into the runtime-dependency install flow orchestrated by `cmInstallCommand.cxx`.

## Risks
The class has a wide constructor surface with many parallel lists, making parser/generator mismatches easy if keywords evolve.

## Test/Build Signals
Compile-time signal is moderate. Runtime tests should validate that each filter list and policy setting reaches generated script output intact.

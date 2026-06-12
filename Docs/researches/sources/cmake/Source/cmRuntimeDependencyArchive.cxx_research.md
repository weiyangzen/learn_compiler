# Research: sources/cmake/Source/cmRuntimeDependencyArchive.cxx

## Purpose
Implements platform-specific runtime dependency discovery orchestration for `file(GET_RUNTIME_DEPENDENCIES)` style workflows.

## Important APIs/data structures
Core APIs are the constructor, `Prepare`, `GetRuntimeDependencies`, tool lookup helpers, exclusion predicates, and accessors for resolved/unresolved path collections. State includes regex vectors for pre/post include/exclude filters, search directories, bundle executable, a polymorphic `cmBinUtilsLinker`, and maps for resolved paths and rpaths.

## Control flow
Construction compiles the caller-provided regex patterns. `Prepare` derives or reads the runtime-dependency platform, chooses the linker implementation (`ELF`, `PE`, or `Mach-O`), and delegates preparation to it. `GetRuntimeDependencies` scans executables, shared libraries, and modules through the linker. Tool resolution prefers explicit makefile variables and otherwise searches platform-specific locations, especially many Visual Studio and registry paths on Windows. Filtering logic applies include-before-exclude semantics and records unique resolved paths plus unresolved names.

## Dependencies
Depends on `cmBinUtilsLinuxELFLinker`, `cmBinUtilsWindowsPELinker`, and `cmBinUtilsMacOSMachOLinker`; uses `cmMakefile`, `cmExecutionStatus`, `cmSystemTools`, `cmList`, `cmStateEnums`, and Windows-only VS/registry helpers.

## Integration points
This class is the shared state hub used by platform linker scanners. It also consults CMake variables such as `CMAKE_GET_RUNTIME_DEPENDENCIES_PLATFORM`, `..._TOOL`, `..._COMMAND`, and `CMAKE_OBJDUMP`.

## Risks
Behavior is highly platform- and environment-dependent. Tool auto-discovery on Windows is extensive and heuristic, so local installations can change results. The resolved-path map allows multiple physical paths per logical dependency name, which downstream consumers must interpret carefully.

## Test/build signals
The explicit platform dispatch and variable lookups indicate that verification needs matrix coverage across Linux, macOS, and Windows plus tests for filter precedence and explicit-tool override behavior.

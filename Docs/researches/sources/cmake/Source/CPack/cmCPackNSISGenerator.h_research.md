# Research: sources/cmake/Source/CPack/cmCPackNSISGenerator.h

## Purpose
Declares the NSIS-specific CPack generator interface. The header defines the override surface that adapts generic CPack packaging to NSIS installers, including component scripting and Windows install-directory behavior.

## Important APIs/Data Structures
- Inherits from `cmCPackGenerator`.
- Factory helper `CreateGenerator64()` exposes a 64-bit-flavored instance.
- Core overrides: `InitializeInternal()`, `PackageFiles()`, `GetOutputExtension()`, `GetOutputPostfix()`, `SupportsSetDestdir()`, `SupportsAbsoluteDestination()`, `SupportsComponentInstallation()`.
- NSIS-specific helpers: `CreateMenuLinks`, `GetListOfSubdirectories`, `CreateComponentDescription`, `CreateSelectionDependenciesDescription`, `CreateDeselectionDependenciesDescription`, `CreateComponentGroupDescription`, `CustomComponentInstallDirectory`, `TranslateNewlines`.
- State: `bool Nsis64`.

## Control Flow
The header shows a two-phase lifecycle: initialization discovers/configures the NSIS toolchain, then packaging emits scripts and runs the compiler. Component description helpers indicate that component/group traversal is central to packaging, and the recursive dependency-description methods show that component dependency propagation is encoded into generated NSIS script rather than handled solely in C++.

## Dependencies
- Base class contract from `cmCPackGenerator`.
- Forward declarations for `cmCPackComponent` and `cmCPackComponentGroup`.
- STL containers for directory lists, dependency-visit sets, and generated script fragments.

## Integration Points
- The class is instantiated through the CPack generator factory using the macro-based RTTI and optional 64-bit creator.
- Its public/protected API is shaped to plug into the generic `DoPackage()` flow implemented by the base generator.
- Template and option naming conventions implied by helper names are part of its integration contract with NSIS template files and CPack option processing.

## Risks
- The interface exposes many generator-specific helper methods, which makes template variables and component metadata tightly coupled to this implementation.
- `Nsis64` changes tool discovery semantics; callers/factory registration must select the intended variant correctly.
- Behavior around absolute destinations and `DESTDIR` support is encoded at the interface level, so regressions here would affect install tree semantics across all NSIS packaging.

## Test/Build Signals
The header compiles cleanly only when the CPack component model and base generator API remain stable. Practical validation comes from building CPack, creating NSIS packages in both monolithic and component modes, and exercising the 64-bit creator path plus capability queries like `SupportsComponentInstallation()`.

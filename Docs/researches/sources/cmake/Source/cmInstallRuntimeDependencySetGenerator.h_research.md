# Research: sources/cmake/Source/cmInstallRuntimeDependencySetGenerator.h

## Purpose
Declares the install generator responsible for writing install script fragments for runtime dependency sets, including Apple install-name/RPATH fixups and generic shared-library installs.

## Important APIs/Data Structures
- `enum class DependencyType { Library, Framework }` selects the Apple helper path.
- Constructor parameters capture the dependency set, install-name/RPATH policy knobs, variable prefixes, destination, permissions, and install-component metadata.
- `Compute(cmLocalGenerator*)` and `GenerateScriptForConfig(...)` form the public/base-class lifecycle.
- Accessors `GetDependencyType()`, `GetRuntimeDependencySet()`, and `GetDestination(...)` expose data used by other install orchestration code.

## Control Flow
The type is configured entirely at construction. Callers invoke `Compute` to bind a local generator, then the inherited install pipeline calls `GenerateScriptForConfig`. Private helpers split the emitted script between library vs. framework handling and between install-name vs. strip fixups.

## Dependencies
The header depends on `cmInstallGenerator` and forward-declares `cmDiagnosticContext`, `cmInstallRuntimeDependencySet`, and `cmLocalGenerator`.

## Integration Points
This declaration is part of the broader install-generator family. Its constructor shape shows it is fed by higher-level install command parsing and by runtime dependency set bookkeeping outside this file.

## Risks
The class stores a raw `cmInstallRuntimeDependencySet*` and a raw `cmLocalGenerator*`, so ownership stays external. Multiple string-prefix fields imply generated-script variable naming must stay consistent with the producer side.

## Test/Build Signals
The API surface shows per-config generation and Apple-specific helper separation are first-class behaviors. Tests should treat `DependencyType`, destination evaluation, and helper emission as stable contracts.

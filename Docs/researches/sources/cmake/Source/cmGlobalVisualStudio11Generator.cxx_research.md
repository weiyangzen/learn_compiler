# Research: sources/cmake/Source/cmGlobalVisualStudio11Generator.cxx

## Purpose
`cmGlobalVisualStudio11Generator.cxx` specializes the Visual Studio 10+ generator layer for the VS11 generation family. Its focus is narrow: enable VS11-specific assembler support, add Windows Phone 8.0 and Windows Store 8.0 toolset selection and validation, enumerate installed Windows CE SDKs from the registry, and expand deployment support semantics for supported target systems.

## Important APIs and data structures
- `EnableLanguage(...)`: marks `ASM_MARMASM` as enabled, adds platform definitions, and then delegates to the Visual Studio 10 generator’s language enablement path.
- `InitializeWindowsPhone(cmMakefile*)`: validates that an appropriate Windows Phone toolset can be selected; otherwise emits a targeted fatal error describing whether the version itself is unsupported or required SDK components are missing.
- `InitializeWindowsStore(cmMakefile*)`: analogous validation for Windows Store support.
- `SelectWindowsPhoneToolset(std::string&) const`: for `SystemVersion == "8.0"` it selects `v110_wp80` only when both phone and desktop toolsets are installed.
- `SelectWindowsStoreToolset(std::string&) const`: for `SystemVersion == "8.0"` it selects `v110` only when both store and desktop toolsets are installed.
- `GetInstalledWindowsCESDKs()`: enumerates Windows CE SDK subkeys and returns those with a readable, non-empty registry path.
- `TargetSystemSupportsDeployment() const`: broadens deployment support to include Windows Phone and Windows Store targets before falling back to the base implementation.
- Registry-probe helpers:
  - `IsWindowsDesktopToolsetInstalled()`
  - `IsWindowsPhoneToolsetInstalled()`
  - `IsWindowsStoreToolsetInstalled()`

## Control flow
1. Construction simply delegates to the VS10 base constructor; most behavior comes from targeted overrides.
2. During language enablement, the file scans the requested language list for `ASM_MARMASM`, sets `MarmasmEnabled` when present, installs platform definitions, and then reuses the parent class’s broader language initialization.
3. When the generator’s target system is Windows Phone or Windows Store, the base VS10 initialization dispatch calls the overridden `InitializeWindowsPhone()` or `InitializeWindowsStore()` here.
4. Each initialization method first tries to select a default platform toolset through the corresponding `SelectWindows*Toolset()` override.
5. For system version `8.0`, toolset selection is conditional on registry-based installation checks:
  - Windows Phone requires both desktop and phone toolsets;
  - Windows Store requires both desktop and store toolsets.
6. If selection fails, initialization emits a more specific fatal error:
  - either the requested `CMAKE_SYSTEM_VERSION` is unsupported by VS11,
  - or the SDK/toolset components needed by CMake are not installed.
7. `TargetSystemSupportsDeployment()` returns `true` for Windows Phone or Windows Store targets, otherwise defers to the VS10 base behavior.
8. `GetInstalledWindowsCESDKs()` performs an isolated registry enumeration flow and returns a filtered set of SDK names whose registry entries resolve to non-empty installation paths.

## Dependencies
- Base class: `cmGlobalVisualStudio10Generator`.
- Core helpers: `cmGlobalGenerator`, `cmGlobalVisualStudioGenerator`, `cmMakefile`, `cmMessageType`, `cmStringAlgorithms`, `cmSystemTools`.
- Registry access through `cmSystemTools::GetRegistrySubKeys` and `ReadRegistryValue`.
- Standard containers: `set`, `vector`, and `string`.

## Integration points
- The file plugs into the VS10 generator’s initialization framework entirely through virtual overrides. It does not replace the broader MSBuild, project-generation, or flag-table logic.
- Registry-based installation helpers are integration points between CMake generator selection and the actual Visual Studio / SDK environment on the host.
- `TargetSystemSupportsDeployment()` affects downstream behavior for generated projects that need debugging or deployment semantics.
- `EnableLanguage()` extends the inherited Visual Studio language enablement path with MARMASM awareness.

## Risks
- All installation checks are registry-based and therefore sensitive to host configuration drift, edition differences, or unusual install layouts.
- Support is intentionally narrow for `SystemVersion == "8.0"`. Requests outside that path fall back to base behavior, so subtle version handling depends on inherited implementations.
- Error handling is configuration-time and fatal. Missing SDK components stop generation rather than degrading gracefully.
- The file assumes both desktop and phone/store components are required together; if Visual Studio packaging changes, these checks could become too strict.

## Test/build signals
- Explicit support signals:
  - Windows Phone 8.0 toolset `v110_wp80`
  - Windows Store 8.0 toolset `v110`
  - `SupportsCustomCommandDepfile()` and `DepfileFormat()` are declared in the header and implemented through inheritance plus override.
- Registry probes are concrete environment signals:
  - desktop toolset registry checks under Visual Studio / WDExpress keys
  - Windows Phone SDK install path key
  - Windows Store VC library key
  - Windows CE SDK enumeration under `Windows CE Tools\\SDKs`
- Fatal diagnostic signals are descriptive and version-aware, especially around `CMAKE_SYSTEM_VERSION` and missing SDK prerequisites.

# Research: sources/cmake/Source/cmExportInstallPackageInfoGenerator.h

## Purpose
Declares the install-tree package-info/CPS exporter.

## Important APIs/data structures
- Inherits from `cmExportPackageInfoGenerator` and `cmExportInstallFileGenerator`.
- Constructor takes `cmInstallExportGenerator*` and `cmPackageInfoArguments`.
- Declares overrides for export naming, main/config generation, install-name handling, C++ modules directory lookup, file-set directory resolution, and file-set property generation.
- Maintains `RequiresConfigFiles`.

## Control flow
- The header shows that package-info install export may produce both a main package document and config-specific side files.
- `GetConfigFileNameSeparator()` returns `'@'`, distinguishing CPS sidecar naming from native CMake config exports.

## Dependencies
- Depends on package-info support, install-export infrastructure, `cm::optional`, and JSON forward declarations.

## Integration points
- Used by install-side package-info command handling outside this subset.
- Combines install relocation logic with CPS serialization helpers from the package-info base class.

## Risks
- `GetExportName()` intentionally returns package name rather than export-set name, which changes diagnostics and destination semantics relative to generic install exporters.
- File-set and module support are more specialized here than in the generic install exporter.

## Test/build signals
- Sidecar naming, package-path generation, and config-file triggering are the core behaviors signaled by this interface.

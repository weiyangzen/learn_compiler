# Research: sources/cmake/Source/cmExportInstallSbomGenerator.h

## Purpose
Declares the install-tree SBOM exporter.

## Important APIs/data structures
- Inherits from `cmExportSbomGenerator` and `cmExportInstallFileGenerator`.
- Constructor takes `cmInstallExportGenerator*` and `cmSbomArguments`.
- Overrides export naming, import-prefix semantics, main/config generation, missing-target handling, interface-dir validation, install-name handling, C++ module hooks, and file-set directory resolution.

## Control flow
- The header shows that SBOM install export follows the install-tree export framework but deliberately relaxes some checks and bypasses normal C++ module side-file logic.
- `GetConfigFileNameSeparator()` uses `'@'`, matching package-info sidecar naming.

## Dependencies
- Depends on install-export support, SBOM support, `cm::optional`, and `cm::string_view`.

## Integration points
- Used by install-side SBOM command handling gated elsewhere.
- Shares install traversal and imported-location computation with the generic install exporter while emitting SPDX documents instead of script/JSON config files.

## Risks
- Relaxed overrides for missing targets and interface-dir checks reduce strictness compared with other install exporters.
- Empty C++ module hooks mean module-aware SBOM support is currently not represented.

## Test/build signals
- The override list highlights the distinctive SBOM behaviors that need explicit integration tests: `@prefix@` path handling, relaxed validation, and config-sidecar generation.

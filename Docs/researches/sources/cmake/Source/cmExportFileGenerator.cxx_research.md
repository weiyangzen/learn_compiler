# Research: sources/cmake/Source/cmExportFileGenerator.cxx

## Purpose
Implements the shared export-file generation core used by all format-specific exporters in this subset. It owns file opening, configuration handling, interface-property harvesting, generator-expression target rewriting, import-detail properties, and custom export-property logic.

## Important APIs/data structures
- File/output APIs: `SetExportFile`, `GenerateImportFile`, `PropertyConfigSuffix`, `GenerateImportConfig`.
- Interface-property APIs: `PopulateInterfaceProperties`, `PopulateFileSetInterfaceProperties`, `PopulateInterfaceLinkLibrariesProperty`, `SetImportDetailProperties`, `SetImportLinkProperty`.
- Rewriting APIs: `AddTargetNamespace`, `ResolveTargetsInGeneratorExpressions`, `ResolveTargetsInGeneratorExpression`, `AddImportPrefix`, `ReplaceInstallPrefix`.
- Internal enums `ExportWhen` and `PropertyType` support C++ module export-property selection.

## Control flow
- Opens output streams in append or atomic-copy-if-different mode.
- Harvests interface properties by preprocessing generator expressions, resolving referenced targets, and optionally validating/exporting C++ module metadata and custom `EXPORT_PROPERTIES`.
- Rewrites generator expressions containing `TARGET_PROPERTY`, `TARGET_NAME`, `LINK_ONLY`, and `COMPILE_ONLY` so exported files reference imported or namespaced targets correctly.
- Adds `IMPORTED_*` detail properties such as location, soname, dependent libraries, multiplicity, and CLR metadata.
- Rejects reserved or generator-expression-containing properties listed in `EXPORT_PROPERTIES`.

## Dependencies
- Uses `cmGeneratorTarget`, `cmGeneratorFileSet`, `cmComputeLinkInformation`, `cmFindPackageStack`, `cmGeneratedFileStream`, `cmLinkItem`, and `cmMakefile`.

## Integration points
- Foundation class for all export emitters in this work item.
- Cooperates with subclass hooks for missing-target handling, namespace resolution, import-prefix rewriting, install-name handling, and diagnostics.

## Risks
- Target-rewrite logic is string-based and therefore sensitive to generator-expression edge cases.
- Exporting custom properties is intentionally restricted; users can hit fatal errors if they try to export reserved or dynamic properties.
- C++ module property export introduces another layer of path rewriting and version-sensitive behavior.

## Test/build signals
- The file is dense with format-agnostic export semantics, so broad end-to-end export tests depend on it heavily.
- High-value regression areas are generator-expression rewriting, missing-target handling, custom `EXPORT_PROPERTIES`, and C++ module property emission.

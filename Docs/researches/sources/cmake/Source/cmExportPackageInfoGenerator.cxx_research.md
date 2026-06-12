# Research: sources/cmake/Source/cmExportPackageInfoGenerator.cxx

## Purpose
Implements the Common Package Specification export writer for targets emitted by CMake export machinery. The file turns target metadata, link relationships, and package arguments into structured JSON suitable for CPS package manifests.

## Important APIs/Data Structures
- `cmExportPackageInfoGenerator::GenerateImportFile` forwards generation to the inherited main-file path.
- `WritePackageInfo` serializes a `Json::Value` tree with stable indentation.
- `CheckVersion` and `CheckDefaultTargets` validate package arguments before emission.
- `GeneratePackageInfo`, `GeneratePackageRequires`, and `GenerateImportTarget` build the top-level package/component JSON objects.
- `GenerateInterface*` helpers map interface properties into CPS fields.
- `NoteLinkedTarget`, `LinkTargets`, and `Requirements` capture dependency relationships discovered while export properties are analyzed.

## Control Flow
The generator starts from `GenerateImportFile`, then relies on the superclass workflow to gather export data and call the helpers in this file. Validation runs first: package version strings are checked against a limited schema set and `DEFAULT_TARGETS` entries are compared against actual exported target names. Generation then builds a package JSON object, emits per-component type information, converts interface properties into CPS fields, records inter-package requirements, and adds per-config properties such as locations, import libraries, dependent libraries, and link languages. C++20 module metadata is emitted only when the target has module sources and a module directory was configured upstream.

## Dependencies
- JsonCpp types and writer APIs.
- `cmsys::RegularExpression` for the `"simple"` version schema.
- `cmGeneratorExpression`, `cmList`, and `cmSystemTools` for property parsing and normalization.
- `cmFindPackageStack`, `cmTarget`, and `cmGeneratorTarget` for imported-target provenance.
- `cmExportSet` and inherited `cmExportFileGenerator` services.

## Integration Points
This implementation is the shared backend for build-tree and install-tree CPS exporters. It plugs into the `cmExportFileGenerator` override surface, depends on upstream export-set population, and uses `FindExportInfo`/`ExportedTargets` to distinguish internal links, imported package links, and cross-export links.

## Risks
- Only the `"simple"` version schema is actually validated; `dpkg`, `rpm`, and `pep440` are accepted without enforcement.
- Non-canonical imported namespaces are treated as fatal errors, so projects with relaxed imported-target naming can fail export.
- Unsupported generator expressions in interface properties are rejected rather than preserved, which can make export behavior stricter than ordinary target evaluation.
- Library names not resolved through `LinkTargets` fall back to raw paths/names and may produce incomplete CPS dependency information.

## Test/Build Signals
Build success here depends on JsonCpp headers, regex support, and the wider export generator hierarchy compiling cleanly. Useful validation signals would be CPS export tests covering version-schema handling, imported-target namespace checks, `DEFAULT_TARGETS` validation, and mixed link/interface property serialization.

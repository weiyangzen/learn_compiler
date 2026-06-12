# Research: sources/cmake/Source/cmExportBuildPackageInfoGenerator.cxx

## Purpose
Implements build-tree export in Common Package Specification (CPS) / package-info form.

## Important APIs/data structures
- `GenerateMainFile()` builds the root JSON package document.
- `GenerateInterfacePropertiesConfig()` emits per-configuration component details.
- The generator inherits package-format helpers such as `GeneratePackageInfo`, `GenerateImportTarget`, `GenerateInterfaceProperties`, and `WritePackageInfo`.

## Control flow
- Collects exports and validates package-level arguments through `CheckPackage()`.
- Builds a root JSON object, sets `cps_path` to `@prefix@`, then creates one component per exported target.
- Populates build-tree interface properties and interface link libraries, de-duplicates include directories, and writes configuration-specific binary/import properties for non-interface targets.
- Calls `GeneratePackageRequires()` before serializing the final JSON.

## Dependencies
- Depends on `cmExportBuildFileGenerator` for target discovery and location properties.
- Depends on `cmExportPackageInfoGenerator` for CPS-specific JSON emission.
- Uses `Json::Value`, `cmList`, and generator-expression helpers.

## Integration points
- Instantiated by `cmExportCommand` for the `PACKAGE_INFO` build-export mode.
- Uses the build exporter’s C++ modules directory when embedding module metadata manifests.

## Risks
- The code populates interface link libraries with `InstallInterface` preprocessing even though this is a build-tree exporter; that asymmetry is intentional in the current code path but worth watching.
- JSON schema assumptions live mostly in the package-info base class, so mismatches can surface indirectly here.

## Test/build signals
- CPS output is structured and deterministic, which makes golden JSON tests viable.
- Include-directory de-duplication and per-config component emission are distinct behaviors to cover.

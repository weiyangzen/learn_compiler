# Research: sources/cmake/Source/cmExportBuildPackageInfoGenerator.h

## Purpose
Declares the build-tree package-info/CPS exporter.

## Important APIs/data structures
- Inherits from `cmExportBuildFileGenerator` and `cmExportPackageInfoGenerator`.
- Constructor takes `cmPackageInfoArguments`.
- Overrides `GenerateMainFile`, no-ops `GenerateImportTargetsConfig`, adds `GenerateInterfacePropertiesConfig`, and returns the configured C++ modules directory.

## Control flow
- The header shows that CPS export keeps its own JSON-oriented main-file workflow instead of the generic per-config import-file model used by CMake config exporters.
- Per-config data is still produced, but it is embedded into JSON component structures rather than emitted as CMake script.

## Dependencies
- Uses `Json::Value` in protected APIs and depends on package-info argument parsing/types.

## Integration points
- Wired into `cmExportCommand` special export handling.
- Shares build-tree target collection and location-property logic with the common build exporter.

## Risks
- The mix of two separate base hierarchies means package-info behavior can change when either the build exporter or package-info base evolves.
- Empty `GenerateImportTargetsConfig` confirms that callers must use the JSON-oriented path, not the generic script-emission path.

## Test/build signals
- Constructor argument validation and JSON component emission are the key functional seams.
- Compile-time signature alignment with both bases is important because of multiple inheritance.

# Research: sources/cmake/Source/cmDyndepCollation.h

## Purpose
Declares the API for collecting and materializing dyndep metadata, especially for C++ modules.

## Important APIs/Data Structures
- Callback bundles:
  - `cmDyndepGeneratorCallbacks` for object/BMI path computation.
  - `cmDyndepMetadataCallbacks` for module-name to BMI-path lookup.
- `cmDyndepCollation` static methods:
  - `AddCollationInformation`
  - `ParseExportInfo`
  - `WriteDyndepMetadata`
  - `IsObjectPrivate`
  - `IsBmiOnly`
- `cmCxxModuleExportInfoDeleter` custom deleter for opaque export-info ownership.

## Control Flow
The API describes a three-stage workflow: collect target-side metadata into JSON, parse it into an opaque export-info object, then consume scan results to write the final dyndep-related metadata outputs.

## Dependencies
Depends on JSON forward declarations, generator-target/source-file forward declarations, `cm::optional`, and standard functional/ownership utilities.

## Integration Points
This header is the seam between generators that know target/file-set structure and later phases that only need opaque export metadata plus scan results.

## Risks
The opaque export-info type hides substantial structure, so callers must respect the intended lifecycle and use the provided deleter. Callback contracts are also central: bad path callbacks will corrupt downstream metadata.

## Test/Build Signals
Compilation validates the cross-subsystem API. Runtime tests should cover all three stages and the helper predicates for visibility and BMI-only objects.

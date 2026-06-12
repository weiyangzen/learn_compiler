# Research: sources/cmake/Source/CTest/cmParseJacocoCoverage.cxx

## Purpose
Implements JaCoCo XML coverage import for Java sources.

## Important APIs/Data Structures
- `LoadCoverageData` orchestrates directory and file loading for JaCoCo reports.
- `ReadJacocoXML` opens one XML report and drives the nested `XMLParser`.
- `RemoveUnCoveredFiles`, `FindJavaFile`, `InitializeJavaFile`, and `LoadSource` handle source discovery and cleanup around the imported coverage data.

## Control Flow
- The loader discovers or receives JaCoCo XML files, parses package/module/file elements, and records line hits keyed by resolved Java source paths.
- A `RoutineToDirectory` map and source-loading helpers bridge between report package names and the actual source-tree layout.
- After import, uncovered placeholder files can be removed so the coverage container reflects only meaningful source entries.

## Dependencies
- Depends on `cmXMLParser`, directory/glob/file-stream helpers, `cmCTest`, `cmCTestCoverageHandlerContainer`, and CMake string/system utilities.

## Integration Points
- This parser is the Java-specific external-report adapter used by the generic coverage handler.
- Integration is mostly about matching JaCoCo package/module naming onto the real source tree.

## Risks
- Package-to-file resolution is the main risk because JaCoCo reports may be produced from build layouts that do not mirror source layout cleanly.
- As with other XML importers, schema variation or missing source roots can lead to silent loss of coverage data.

## Test/Build Signals
- Signals include discovered Java source files, successful XML parses, and non-empty imported line-hit vectors for the matched source tree.

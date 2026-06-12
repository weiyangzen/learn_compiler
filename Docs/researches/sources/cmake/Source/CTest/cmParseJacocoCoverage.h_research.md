# Research: sources/cmake/Source/CTest/cmParseJacocoCoverage.h

## Purpose
Declares the JaCoCo coverage parser used to import Java coverage into the CTest coverage container.

## Important APIs/Data Structures
- Public state `PackageName`, `FileName`, `ModuleName`, and `CurFileName` reflects the parser’s need to carry contextual XML state across nested callbacks.
- Private helpers `RemoveUnCoveredFiles`, `ReadJacocoXML`, `SplitString`, `FindJavaFile`, `InitializeJavaFile`, and `LoadSource` define the source-mapping and cleanup contract.
- The `RoutineToDirectory` map is the persistent index used to translate report names into actual source locations.

## Control Flow
- Callers instantiate the parser and ask it to load one or more reports; the implementation manages all XML traversal and source discovery internally.

## Dependencies
- Depends on forward declarations plus standard map/string/vector types.

## Integration Points
- Integrated with the coverage handler as the Java-specific external importer.

## Risks
- The exposed parser-context members mean the implementation and layout are tightly coupled.
- Coverage quality is only as good as the package/file resolution logic behind the private helpers.

## Test/Build Signals
- Signal is whether imported JaCoCo reports can be correlated with real Java sources and retained for later XML submission.

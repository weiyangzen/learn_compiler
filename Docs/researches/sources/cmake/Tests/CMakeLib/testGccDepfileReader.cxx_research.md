# Research: sources/cmake/Tests/CMakeLib/testGccDepfileReader.cxx

## Purpose
Compares parsed GCC-style `.d` depfiles against adjacent plain-text expectation files.

## Important APIs/Data Structures
- `cmReadGccDepfile`.
- `cmGccDepfileContent` and `cmGccStyleDependency`.
- Helpers `readPlainDepfile`, `compare(...)`, and `dump(...)`.

## Control Flow
- Requires the source directory as a runtime argument.
- Iterates `deps1` through `deps7`, pairing each `.d` file with a `.txt` expectation; `deps6` is intentionally absent.
- If the expectation text exists, reads the `.d` file, converts the `.txt` fixture into structured rules/paths, and compares them entry-by-entry.
- If the expectation text is absent, asserts that reading the `.d` file fails.
- Dumps actual and expected parsed content on mismatch.

## Dependencies
- Includes `cmGccDepfileReader.h`, `cmGccDepfileReaderTypes.h`, `cmsys/FStream.hxx`, `cmSystemTools.h`, and `cm::optional`.
- Depends on adjacent `testGccDepfileReader_data/*.txt` and corresponding `.d` files in the source tree.

## Integration Points
- Validates depfile parsing used by compile/dependency scanning features in CMake generators.
- The plain-text fixture format serves as a stable, human-readable expected representation decoupled from parser internals.

## Risks
- The test assumes the numbered `.d` fixtures exist except for the intentional missing case; fixture drift breaks the loop.
- Escaping/path semantics in depfiles are subtle, so platform-specific path handling changes may have broad impact here.

## Test/Build Signals
- Aggregated under `CMakeLibTests` with `${CMAKE_CURRENT_SOURCE_DIR}` passed as an argument.
- Includes both success and intentional-failure coverage.

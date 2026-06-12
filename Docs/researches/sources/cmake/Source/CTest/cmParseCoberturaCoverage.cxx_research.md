# Research: sources/cmake/Source/CTest/cmParseCoberturaCoverage.cxx

## Purpose
Implements Cobertura-style XML coverage parsing used for Python `coverage xml` and other tools that emit the same schema.

## Important APIs/Data Structures
- The nested `XMLParser` is the format reader that tracks source roots, current file, and line hit counts while walking the XML.
- `ReadCoverageXML` opens the XML file, invokes the parser, and transfers hits into the coverage container.
- The class-level `inSources`, `inSource`, `filepaths`, and `CurFileName` state declared in the header shape how file paths are resolved.

## Control Flow
- Parsing starts by opening the XML report and feeding it to the nested parser.
- The parser first captures source-root information from `<sources>`/`<source>` elements, then maps per-class or per-file line hits into coverage vectors keyed by resolved file path.

## Dependencies
- Depends on `cmXMLParser`, `cmsys::FStream`, `cmCTest`, `cmCTestCoverageHandlerContainer`, and CMake string/system helpers.

## Integration Points
- Used when CTest imports external coverage reports instead of generating native coverage itself.
- Path resolution from Cobertura source roots into actual repository files is the critical integration seam with the rest of the build tree.

## Risks
- Cobertura reports vary across producers, so source-root interpretation and file-path matching are the main fragility points.
- If source roots are incomplete or ambiguous, coverage can attach to the wrong file or disappear entirely.

## Test/Build Signals
- Signals include parser success/failure, optional coverage logging, and downstream visibility of imported line-hit data for the resolved source files.

# Research: sources/cmake/Source/CTest/cmParseCoberturaCoverage.h

## Purpose
Declares the Cobertura-XML coverage parser adapter used by CTest.

## Important APIs/Data Structures
- Public interface consists of construction plus `ReadCoverageXML`, reflecting that the parser operates on one XML report at a time.
- Interface state `inSources`, `inSource`, `filepaths`, and `CurFileName` captures the source-root and current-file tracking needed while parsing.
- The nested `XMLParser` type hides the SAX-style event handling details from callers.

## Control Flow
- Callers instantiate the object with a coverage container and `cmCTest`, then feed a Cobertura XML file for in-place import.

## Dependencies
- Depends on forward declarations plus standard strings/vectors in the interface.

## Integration Points
- Integrated as one of several external-report importers used by the coverage handler.

## Risks
- Public mutable parse-state members make the type lightweight but also tie implementation details to the class layout.
- Any schema drift in upstream Cobertura producers must be handled in the implementation without much protection from the interface.

## Test/Build Signals
- Signal is whether `ReadCoverageXML` can successfully import external XML reports and populate the shared coverage model.

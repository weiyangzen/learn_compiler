# Research: sources/cmake/Source/CTest/cmCTestTestMeasurementXMLParser.h

## Purpose
Declares the lightweight XML parser object used to decode one CTest measurement element from raw test output.

## Important APIs/Data Structures
- Public data members `CharacterData`, `ElementName`, `MeasurementName`, and `MeasurementType` are the parser state that callers inspect after parsing.
- Overrides `StartElement`, `EndElement`, and `CharacterDataHandler` from `cmXMLParser`; `EndElement` is intentionally a no-op.

## Control Flow
- The expected lifecycle is instantiate parser, feed an extracted measurement XML fragment, then read the populated fields directly.
- This header intentionally keeps the type simple and stateful instead of wrapping results in a richer object.

## Dependencies
- Depends on the `cmXMLParser` base class and `std::string` only.

## Integration Points
- Used by test-output parsing code in CTest rather than by general-purpose XML infrastructure.

## Risks
- The public mutable fields make the class easy to use but also easy to misuse if a caller forgets to reset or scope parser instances.
- No schema-level guarantees are encoded here; callers must know what tags and attributes they expect.

## Test/Build Signals
- The main signal is whether callers observe consistent measurement metadata after parsing extracted fragments.

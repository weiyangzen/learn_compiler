# Research: sources/cmake/Source/CTest/cmCTestTestMeasurementXMLParser.cxx

## Purpose
Implements a tiny XML parser used to capture one measurement element from test output. It is intentionally narrow and only records the current element name, attributes, and accumulated character data.

## Important APIs/Data Structures
- `StartElement` resets accumulated character data, records the current XML element name, and extracts `name`/`type` attributes into `MeasurementName` and `MeasurementType`.
- `CharacterDataHandler` appends raw text content into `CharacterData` so the caller can interpret measurement payloads after parsing.

## Control Flow
- On each element open, the parser clears prior text state and snapshots the element metadata.
- As the base XML parser streams text callbacks, character content is accumulated verbatim for later consumption by higher-level test-result code.

## Dependencies
- Depends only on the paired header, `cmXMLParser`, and `cstring` for attribute-name comparison.

## Integration Points
- Consumed by the test handler when it extracts inline measurement XML from test stdout/stderr and needs to turn it into structured measurement fields.

## Risks
- The parser assumes a very small attribute vocabulary and does not validate schema; unexpected tag shapes will simply be under-interpreted.
- Because it resets state on each `StartElement`, callers must scope parser reuse correctly.

## Test/Build Signals
- There is no standalone build/test harness here; the signal is indirect through correct extraction of measurement names, types, and payloads in higher-level test XML.

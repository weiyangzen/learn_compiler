# Research: sources/cmake/Source/cmXMLWriter.h

## Purpose
Declares a small XML-writing framework consisting of a stateful writer plus RAII document/element helpers.

## Important APIs/Data Structures
- `cmXMLWriter` exposes document, element, attribute, content, comment, CDATA, doctype, processing-instruction, fragment, and indentation APIs.
- Templated `Attribute` and `Content` methods route strings through `cmXMLSafe` while passing numeric/time-like values through conversion helpers.
- `cmXMLDocument` and `cmXMLElement` are scope-based wrappers that automatically call `StartDocument`/`EndDocument` and `StartElement`/`EndElement`.

## Control Flow
Callers can use the low-level writer directly or rely on RAII helpers to enforce balanced XML structure. Conversion helpers distinguish attribute escaping, content escaping, `time_point` conversion to `time_t`, and `cmDuration` conversion to a scalar count.

## Dependencies
- Standard streams, time/chrono types, stack, strings, and vectors.
- `cmDuration.h` and `cmXMLSafe.h`.

## Integration Points
This header provides a reusable XML serialization utility for any CMake subsystem that wants structured output without direct string concatenation.

## Risks
The type is powerful but stateful, so callers mixing direct writer calls and RAII wrappers must maintain proper nesting. Numeric and time conversions are convenient but hide formatting choices that may matter to some consumers.

## Test/Build Signals
Coverage should include both direct and RAII-style usage, especially attribute/content escaping and automatic closure behavior.

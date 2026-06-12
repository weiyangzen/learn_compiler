# Research: sources/cmake/Source/cmXMLParser.h

## Purpose
Declares a reusable SAX-style XML parser base class around Expat.

## Important APIs/Data Structures
- Parsing entry points: `Parse`, `ParseFile`, `InitializeParser`, `ParseChunk`, `CleanupParser`.
- Error-callback support via `using ReportFunction` and `SetErrorCallback`.
- Protected virtual hooks: `ParsingComplete`, `StartElement`, `EndElement`, `CharacterDataHandler`, `ReportXmlParseError`, `ReportError`, and `ParseBuffer`.
- Static helper `FindAttribute` simplifies subclass attribute lookup.

## Control Flow
The interface supports both one-shot and incremental parsing. Subclasses customize behavior by overriding event handlers rather than replacing the parser engine itself.

## Dependencies
- `std::string`.
- Expat callback bridge declarations wrapped in `extern "C"`.

## Integration Points
This is a base utility for any CMake component that wants lightweight XML parsing without depending directly on Expat APIs.

## Risks
The header exposes `Parser` as a raw `void*` to keep Expat out of the public type surface, which is practical but opaque. Subclass authors need to understand that error-state management happens through `ParseError` and callback methods.

## Test/Build Signals
Compile-time coverage is broad because many XML consumers may include this header. Functional coverage comes from subclass tests and direct parse-error handling tests.

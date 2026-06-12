# Research: sources/cmake/Source/cmXMLParser.cxx

## Purpose
Implements a small Expat-backed XML parsing base class used by CMake’s SAX-style XML consumers.

## Important APIs/Data Structures
- High-level parsing methods: `Parse`, `ParseFile`, `InitializeParser`, `ParseChunk`, and `CleanupParser`.
- Callback hooks for subclasses: `StartElement`, `EndElement`, `CharacterDataHandler`, `ParsingComplete`, `ReportXmlParseError`, and `ReportError`.
- Free functions `cmXMLParserStartElement`, `cmXMLParserEndElement`, and `cmXMLParserCharacterDataHandler` bridge Expat callbacks back into the class.

## Control Flow
`Parse` is a convenience wrapper that initializes the parser, submits one full chunk, and finalizes parsing. `ParseFile` reads an entire file into memory before delegating to `Parse`. For streaming use cases, callers can split work across `InitializeParser`, repeated `ParseChunk` calls, and `CleanupParser`.

Expat callbacks are routed into virtual methods that subclasses override. Parse errors call `ReportXmlParseError`, which extracts line/column/error-code details from Expat and forwards them to either a user-supplied callback or stderr.

## Dependencies
- `cm3p/expat.h` for XML parsing.
- `cmsys/FStream.hxx` for file input.
- Standard I/O and stringstream utilities.

## Integration Points
Subclasses such as platform or plist parsers inherit this base and override the element and text handlers. Error callbacks let callers integrate parse diagnostics into other reporting systems.

## Risks
`ParseFile` reads the whole file into memory rather than streaming. The default `StartElement` and `EndElement` write to stdout, which is acceptable for a base class only if subclasses always override them in production usage. `ParsingComplete` exists but is not consulted by the current `ParseFile` implementation, so early-stop semantics are limited to chunked users.

## Test/Build Signals
Tests should cover normal parsing, malformed XML, chunked parsing, double initialization, cleanup without initialization, and callback-based error reporting. Build coverage depends on bundled Expat availability.

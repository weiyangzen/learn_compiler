# Research: sources/cmake/Source/cmDocumentationFormatter.h

## Purpose
Declares the plain-text formatter used to print CMake documentation sections to streams.

## Important APIs/Data Structures
- `Format(cm::string_view)`.
- `PrintSection(std::ostream&, cmDocumentationSection const&)`.
- `PrintFormatted(std::ostream&, std::string const&)`.
- `SetIndent` and `TEXT_WIDTH`.
- Internal state: `TextIndent`.

## Control Flow
Clients can either ask for a formatted string or stream output directly. Indentation is mutable state, allowing callers or section printers to adjust wrapping behavior contextually.

## Dependencies
Uses streams, strings, and `cm::string_view`, and forward declares `cmDocumentationSection`.

## Integration Points
The class is embedded in `cmDocumentation` and consumes `cmDocumentationSection` objects populated by the various tool frontends.

## Risks
Because indentation is stored on the formatter object, nested or concurrent use of a shared formatter would need discipline. The declared private helpers indicate implementation details that callers should not rely on.

## Test/Build Signals
Header-level confidence is mainly through downstream formatting tests. The fixed text width is a stable observable contract.

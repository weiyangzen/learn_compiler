# Research: sources/cmake/Source/cmXMLSafe.h

## Purpose
Declares a lightweight XML-escaping wrapper that can be streamed or converted to a string.

## Important APIs/Data Structures
- Constructors from `char const*` and `std::string const&`.
- `Quotes(bool)` to control attribute-style escaping.
- `str()` to get an escaped `std::string`.
- Private fields `Data`, `Size`, and `DoQuotes` hold a non-owning view plus formatting mode.

## Control Flow
The type is a formatting adapter rather than a parser: callers construct it around existing text, optionally change quote behavior, and then stream or stringify it.

## Dependencies
- Standard forward declarations for I/O and `std::string`.

## Integration Points
Most direct use is through `cmXMLWriter`, which wraps attributes and content with `cmXMLSafe` automatically.

## Risks
The object is non-owning by design, so lifetime errors are possible if a temporary backing string disappears before output. The simple interface hides the fact that invalid UTF-8 is handled with diagnostic placeholders instead of hard failure.

## Test/Build Signals
Header-level tests are indirect through stream output and XML writer behavior.

# Research: sources/cmake/Source/cmXMLSafe.cxx

## Purpose
Implements escaping and validation of string data before it is written into XML content or attribute values.

## Important APIs/Data Structures
- Constructors accept either `char const*` or `std::string const&`.
- `Quotes(bool)` toggles whether quotes and apostrophes are escaped.
- `str()` materializes the escaped output.
- `operator<<` performs the actual UTF-8-aware transformation.

## Control Flow
The stream operator walks the input byte range one UTF-8 codepoint at a time via `cm_utf8_decode_character`. Valid XML characters are either emitted directly or escaped as entities for `&`, `<`, `>`, quotes, and apostrophes; carriage returns are discarded. Invalid Unicode codepoints become `[NON-XML-CHAR-0x...]`, and invalid UTF-8 bytes become `[NON-UTF-8-BYTE-0x...]`.

## Dependencies
- `cm_utf8.h` for UTF-8 decoding.
- Standard formatting utilities for building error markers.

## Integration Points
This class is consumed heavily by `cmXMLWriter` so callers can safely pass raw strings into XML content or attributes without reimplementing escaping rules.

## Risks
The `std::string` constructor stores `c_str()` rather than copying, so the original string must outlive the `cmXMLSafe` object, matching the class comment but requiring care. Invalid input is preserved as readable markers rather than rejected, which is good for diagnostics but may be surprising if strict XML validity is expected.

## Test/Build Signals
Tests should cover entity escaping, quote toggling, invalid UTF-8, forbidden XML codepoints, CR handling, and mixed multibyte input. Build coverage also depends on `cm_utf8` helpers.

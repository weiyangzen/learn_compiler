# Research: sources/bison/src/print-xml.h

## Purpose
`print-xml.h` declares the XML/HTML report generation APIs and the small formatting/escaping helpers shared around that output path.

## Important APIs/Data Structures
- Formatting helpers:
  - `xml_indent(FILE *out, int level)`,
  - `xml_puts(FILE *, int, char const *)`,
  - `xml_printf(FILE *, int, char const *, ...)`.
- Escaping helpers:
  - `char const *xml_escape_n(int n, char const *str)`,
  - `char const *xml_escape(char const *str)`.
- Output entry points:
  - `print_xml()`,
  - `print_html()`.
- No public structs are exposed; buffer management remains private to the implementation.

## Control Flow
- This header allows callers to invoke XML generation directly and, when appropriate, follow it with HTML conversion.
- Formatting helpers support implementation-local structured output but are also declared here for cross-file reuse if needed.

## Dependencies
- Includes `<stdio.h>` because the API surface is `FILE *` based.
- Signature compatibility depends on the implementation in `print-xml.c`.

## Integration Points
- Used by whichever reporting orchestrator decides between text, XML, and HTML output modes.
- Encapsulates the XML escape contract so callers do not reimplement entity escaping inconsistently.

## Risks
- The escaping API returns pointers to implementation-managed buffers; callers must treat them as short-lived.
- As with other tiny headers, the main failure mode is drift from the implementation.

## Test/Build Signals
- Compile-time validation comes from matching declarations/definitions.
- Runtime validation comes from well-formed XML/HTML output and correct escaping of special characters in grammar symbols and metadata.

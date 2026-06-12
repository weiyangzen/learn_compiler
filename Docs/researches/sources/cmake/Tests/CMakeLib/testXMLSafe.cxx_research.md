# Research: sources/cmake/Tests/CMakeLib/testXMLSafe.cxx

## Purpose
This file verifies XML-safe text escaping and invalid-byte reporting through `cmXMLSafe`.

## Important APIs/Data Structures
- `test_pair` mapping input strings to expected serialized output.
- Static `pairs` array covering preserved UTF-8 copyright text, escaped angle brackets and ampersands, invalid XML control characters, and invalid UTF-8 bytes.
- `cmXMLSafe` streamed into `std::ostringstream`.

## Control Flow
- `testXMLSafe` iterates through `pairs` until the null terminator entry.
- For each pair it constructs `cmXMLSafe`, streams it into `oss`, and compares the result to the expected string.
- Any mismatch prints both expected and actual output and sets `result = 1`.
- The final aggregate result is returned.

## Dependencies
- `cmXMLSafe.h`.
- Standard stream/string headers and C stdio.
- `cmConfigure.h`.

## Integration Points
- Exercises the formatting boundary used when raw text must be embedded safely in XML output.
- The expectations document how non-XML characters and malformed UTF-8 bytes are surfaced as explicit placeholder markers rather than silently dropped.

## Risks
- The test covers only a small curated sample of XML-escaping and UTF-8 error cases.
- Expected marker text is exact, so any change in wording or escaping policy would require fixture updates.

## Test/Build Signals
- Returns `1` if any transformed output differs from the expected string.
- Prints `expected [...] got [...]` diagnostics for mismatches.
- Returns `0` on success.

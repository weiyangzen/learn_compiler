# Research: sources/cmake/Source/CPack/WiX/cmWIXRichTextFormatWriter.cxx

## Purpose
Implements conversion from plain text/UTF-8 input into a minimal RTF document suitable for WiX license text.

## Important APIs/Data Structures
- Constructor and destructor open/close the RTF document, write header metadata, and terminate the file.
- `AddText()` escapes RTF metacharacters, converts newlines to `\par`, and decodes UTF-8 into RTF `\uN?` sequences.
- `WriteHeader()`, `WriteFontTable()`, `WriteColorTable()`, `WriteGenerator()`, and `WriteDocumentPrefix()` build the fixed RTF preamble.
- `EmitUnicodeCodepoint()`, `EmitUnicodeSurrogate()`, and `EmitInvalidCodepoint()` handle Unicode and malformed byte sequences.

## Control Flow
Construction writes the outer group and document preamble. `AddText()` scans bytes one at a time, taking ASCII fast paths and explicit multi-byte UTF-8 branches. Destruction closes the group and writes WordPad-compatible trailer bytes.

## Dependencies
Uses `cmVersion` only to stamp the generator string.

## Integration Points
Used by `cmCPackWIXGenerator::CreateLicenseFile()` when the source license file is plain text rather than RTF.

## Risks
UTF-8 decoding is handwritten and tolerant of invalid bytes by emitting highlighted placeholders rather than failing. That preserves output generation but may mask corrupted license input.

## Test/Build Signals
A good focused test target: ASCII escaping, UTF-8 multilingual text, newline handling, BOM stripping, and invalid-byte rendering.

# Research: sources/cmake/Source/cmDocumentationFormatter.cxx

## Purpose
Implements plain-text formatting for CMake documentation sections, including word wrapping, paragraph handling, preservation of indented preformatted blocks, and two-column section rendering.

## Important APIs/Data Structures
- `Format`, `PrintSection`, and `PrintFormatted`.
- Internal helpers `FormatLine`, plus private declaration-backed `PrintPreformatted`, `PrintParagraph`, and `PrintColumn` are not used here.
- Constants `TEXT_WIDTH`, `EOL`, `SPACE`, `TWO_SPACES`, and padding storage.

## Control Flow
`Format` splits input into lines, distinguishes preformatted indented blocks from normal text, wraps normal text to `TEXT_WIDTH`, preserves blank lines, and inserts extra spacing after sentence-ending periods. `PrintSection` prints the section heading and then each `cmDocumentationEntry` either as a two-column `name = description` row or as a standalone formatted paragraph.

## Dependencies
Depends on `cmDocumentationEntry`, `cmDocumentationSection`, tokenization helpers from `cmStringAlgorithms`, and stream formatting utilities.

## Integration Points
Used by `cmDocumentation` to render command-line help assembled from in-memory sections. The formatter assumes the section/entry conventions established by the documentation subsystem.

## Risks
Wrapping behavior is hand-rolled and sensitive to tokenization and indentation conventions. The file declares private helper methods in the header that are not implemented here, suggesting either legacy API residue or future extension points to watch.

## Test/Build Signals
Useful tests include long-option wrapping, empty paragraphs, preformatted blocks, sentence spacing, and entries with names longer than the fixed left-column width.

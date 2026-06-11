# Research: sources/binutils-gdb/gprofng/src/SAXParserFactory.cc

Source group: `group-000471-429faed3b5de`
Grouped report: `Docs/researches/groups/group-000471-429faed3b5de_research.md`

## `sources/binutils-gdb/gprofng/src/SAXParserFactory.cc`
- Purpose: implements a tiny non-validating SAX-like parser and factory, plus private `Attributes` and exception classes.
- Important symbols:
  - `AttributesP` stores parallel `names`/`values` vectors.
  - `SAXException` and `SAXParseException` carry message and line/column metadata.
  - `SAXParserP` implements whole-file parsing with helpers `nextch`, `parseName`, `parseString`, `decodeString`, `parseAttributes`, `parseTag`, `parseDocument`.
  - `SAXParserFactoryP::newSAXParser` returns `SAXParserP`.
  - `DefaultHandler::dump_startElement` is a debug helper.
- Dependencies: `util`, `vec`, `DefaultHandler`, `SAXParser`, `SAXParserFactory`, `StringBuilder`, stdio/file APIs.
- Integration role: supplies an in-tree XML parser instead of relying on an external SAX library.
- Risks:
  - Reads the entire file into memory before parsing.
  - Parser is deliberately minimal: no namespace handling, no validation, limited entity decoding, and naive declaration/comment skipping.
  - `parseName` only accepts `[A-Za-z][A-Za-z0-9_]*`, excluding common XML name characters like `:`, `-`, and `.`.
  - `decodeString` only handles lowercase hex in `%XX%` and a few named entities.
  - Recursive `parseTag` can overflow on deeply nested XML.
- Study notes:
  - Error recovery is shallow: it reports via `DefaultHandler::error` and scans forward to the next `>`.
  - Text nodes are split into `characters` vs `ignorableWhitespace` based on whether any non-whitespace was seen.

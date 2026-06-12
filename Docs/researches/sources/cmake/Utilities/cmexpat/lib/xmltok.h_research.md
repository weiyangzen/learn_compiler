# Research: sources/cmake/Utilities/cmexpat/lib/xmltok.h

## Purpose
`xmltok.h` defines Expat's tokenizer interface: token constants, parser states, attribute and position structures, the `ENCODING` virtual table, tokenizer dispatch macros, and APIs for XML declaration parsing, encoding initialization, character conversion, and unknown-encoding support.

## Important APIs/Data Structures
- Token constants span partial/error conditions, content tokens, prolog tokens, element-model operators, attribute-value tokens, CDATA close, namespace-prefixed names, and `XML_DTD`-specific ignore-section tokens.
- Parser-state constants identify scanner slots: `XML_PROLOG_STATE`, `XML_CONTENT_STATE`, `XML_CDATA_SECTION_STATE`, and optionally `XML_IGNORE_SECTION_STATE`.
- `POSITION` stores zero-based `lineNumber` and `columnNumber`.
- `ATTRIBUTE` packages attribute name/value spans plus a `normalized` flag.
- `SCANNER` defines the function pointer type used by tokenizer states.
- `enum XML_Convert_Result` reports whether conversions completed, hit incomplete input, or exhausted output buffers.
- `struct encoding` is the core polymorphic interface. It owns scanner arrays, literal scanners, name helpers, attribute extraction, char-reference parsing, predefined-entity resolution, position updates, public ID validation, and UTF-8/UTF-16 converters, plus `minBytesPerChar`, `isUtf8`, and `isUtf16` flags.
- `INIT_ENCODING` couples a bootstrap `ENCODING` object with the eventual resolved encoding pointer storage.
- Public functions include:
  - `XmlParseXmlDecl()` / `XmlParseXmlDeclNS()`
  - `XmlInitEncoding()` / `XmlInitEncodingNS()`
  - `XmlGetUtf8InternalEncoding()` / `XmlGetUtf8InternalEncodingNS()`
  - `XmlGetUtf16InternalEncoding()` / `XmlGetUtf16InternalEncodingNS()`
  - `XmlUtf8Encode()`, `XmlUtf16Encode()`
  - `XmlSizeOfUnknownEncoding()`
  - `XmlInitUnknownEncoding()` / `XmlInitUnknownEncodingNS()`

## Control Flow
- Callers generally start with `XmlInitEncoding*()` to install bootstrap scanners, then use `XmlTok()` or its convenience macros (`XmlPrologTok`, `XmlContentTok`, `XmlCdataSectionTok`) to classify the next token.
- Once a token span is known, helper macros dispatch through the encoding vtable for attribute extraction, name checks, entity recognition, position maintenance, or character conversion.
- Literal tokenization is a second-stage path reached through `XmlLiteralTok()` and its attribute/entity value wrappers.

## Dependencies
- Relies on Expat platform macros and types such as `XML_Size`, `PTRCALL`, `PTRFASTCALL`, and `XMLCALL`, brought in through upstream Expat headers before inclusion.
- Namespace variants are part of the same header surface, guarded by separate function names rather than distinct structs.

## Integration Points
- This header is the primary contract between Expat's lexical layer and the parser, role assignment, and client-provided unknown-encoding callbacks.
- `xmlrole.h` includes it to reuse token and encoding definitions.
- The `CONVERTER` callback type lets client or upper-layer code integrate non-built-in encodings into the tokenizer.

## Risks
- The API is heavily macro-based; misuse of state indexes or vtable macros can compile cleanly but fail at runtime.
- Many semantics depend on compile-time feature flags (`XML_DTD` especially), so consumers must match the library build configuration.
- The `ENCODING` struct is effectively a manually managed vtable ABI; adding or reordering fields would be highly breaking.

## Test/Build Signals
- The header is C/C++ compatible via `extern "C"` guards, indicating mixed-language embedding expectations.
- The declared constants and function families reflect a tokenizer designed for incremental parsing, so integration tests should include chunked input and partial-token boundaries.
- Separate namespace-aware APIs indicate there are parallel test paths for `XML_NS` and non-`XML_NS` builds.

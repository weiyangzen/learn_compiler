# Research: sources/cmake/Utilities/cmexpat/lib/xmltok_ns.c

## Purpose
`xmltok_ns.c` is an include-time wrapper that binds the generic tokenizer infrastructure in `xmltok.c` to concrete namespace-aware or namespace-unaware exported entry points. It supplies encoding tables, bootstrap scanners, internal-encoding getters, and XML declaration parsing front doors for one naming variant at a time.

## Important APIs/Data Structures
- Exported functions produced when included:
  - `NS(XmlGetUtf8InternalEncoding)()`
  - `NS(XmlGetUtf16InternalEncoding)()`
  - `NS(XmlInitEncoding)(INIT_ENCODING *p, const ENCODING **encPtr, const char *name)`
  - `NS(XmlParseXmlDecl)(...)`
- `NS(encodings)[]` is the static mapping from logical encoding indexes to concrete `ENCODING` instances for the current namespace variant.
- `NS(initScanProlog)` and `NS(initScanContent)` are small wrappers around `initScan(...)` with the right parser-state argument.
- `NS(findEncoding)` converts the declared encoding name to UTF-8 using `XmlUtf8Convert`, then resolves it with `getEncodingIndex()`.

## Control Flow
- `XmlInitEncoding` stores the externally requested encoding index, installs prolog/content bootstrap scanners into `p->initEnc`, sets `updatePosition = initUpdatePosition`, and publishes the bootstrap encoding via `encPtr`.
- The first tokenizer calls run through `initScanProlog` or `initScanContent`, which delegate to `initScan` in `xmltok.c` for BOM sniffing and final encoding selection.
- `XmlParseXmlDecl` delegates declaration parsing to `doParseXmlDecl`, supplying the variant-specific `findEncoding` callback.
- UTF-16 internal encoding selection is resolved by compile-time `BYTEORDER` when available, otherwise by a runtime endian probe.

## Dependencies
- This file is included by `xmltok.c` and depends on symbols defined there: static encoding instances, `initScan`, `getEncodingIndex`, `doParseXmlDecl`, `initUpdatePosition`, and encoding name constants.
- Requires the includer to define naming macros `NS(x)` and `ns(x)`, plus `XML_TOK_NS_C`.

## Integration Points
- `xmltok.c` includes this file once for the base API names and optionally again under `XML_NS` for the `...NS` symbol family.
- Public functions declared in `xmltok.h` for namespace and non-namespace modes are implemented through this wrapper, not handwritten separately.
- Parser bootstrap depends on these functions to get from raw bytes to a stable `ENCODING` instance before ordinary tokenization begins.

## Risks
- Because this file is include-generated, symbol naming depends entirely on macro discipline in the includer; mistakes create duplicate or missing exported functions.
- The encoding table order must stay aligned with the enum in `xmltok.c`; the file comment and array shape both imply a tight positional contract.
- `findEncoding` truncates the converted encoding name to a fixed 128-byte stack buffer, which is acceptable for expected XML encoding names but still a hard boundary worth remembering.

## Test/Build Signals
- The top comment explicitly says "This file is included!", confirming it is template-like infrastructure rather than a standalone translation unit.
- Endianness handling and dual inclusion under `XML_NS` imply that build verification should cover both namespace modes and at least one UTF-16 path.
- Success of early parser bootstrap is concentrated here, so failures often appear as inability to parse XML declarations or BOM-prefixed input correctly.

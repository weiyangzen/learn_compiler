# Research: sources/cmake/Utilities/cmexpat/lib/expat.h

## Purpose
This is the public Expat API header exposed to code that creates parsers, registers callbacks, feeds XML bytes, inspects errors, and configures optional parser behavior. In the vendored CMake build it is still the canonical interface, but actual feature availability is constrained by the generated `expat_config.h`.

## Important APIs/data structures
- Core opaque type:
  - `XML_Parser` as a pointer to `XML_ParserStruct`.
- Scalar and status types:
  - `XML_Bool`, `enum XML_Status`, `enum XML_Error`, `enum XML_Parsing`, `XML_ParsingStatus`.
- Content model types:
  - `XML_Content`, `struct XML_cp`, `enum XML_Content_Type`, `enum XML_Content_Quant`.
- Memory customization:
  - `XML_Memory_Handling_Suite`
  - `XML_MemMalloc`, `XML_MemRealloc`, `XML_MemFree`
- Parser lifecycle:
  - `XML_ParserCreate`, `XML_ParserCreateNS`, `XML_ParserCreate_MM`, `XML_ParserReset`, `XML_ParserFree`
- Incremental parsing:
  - `XML_Parse`, `XML_GetBuffer`, `XML_ParseBuffer`, `XML_StopParser`, `XML_ResumeParser`
- Handler registration surface:
  - element, character data, PI, comment, CDATA, doctype, entity, notation, namespace, encoding, skipped entity, and declaration callbacks
- State/query helpers:
  - `XML_GetErrorCode`, `XML_ErrorString`, line/column/byte accessors, `XML_GetInputContext`, `XML_GetSpecifiedAttributeCount`, `XML_GetIdAttributeIndex`
- Feature and hardening APIs:
  - `XML_GetFeatureList`
  - `XML_SetHashSalt`
  - attack-protection and allocation-tracker setters
  - `XML_SetReparseDeferralEnabled`
- External entity support:
  - `XML_ExternalEntityParserCreate`
  - `XML_SetExternalEntityRefHandler`
  - `XML_SetParamEntityParsing`

## Control flow
- Typical control flow is callback-driven:
  1. Create parser with optional namespace and memory options.
  2. Register user data and chosen handlers.
  3. Optionally set encoding, base URI, foreign DTD behavior, parameter entity mode, hash salt, or protection thresholds.
  4. Feed bytes through `XML_Parse` or `XML_ParseBuffer`.
  5. Expat invokes registered callbacks as syntax events occur.
  6. Callers may stop or suspend parsing from certain callbacks, then resume later.
  7. On error, callers inspect `XML_GetErrorCode` and location APIs.
  8. Free parser and any retained content models.
- The header also encodes several one-way sequencing rules in comments and signatures:
  - some setters must run before parsing starts
  - external parameter entities must be parsed synchronously
  - child parsers for external entities resume independently.

## Dependencies
- Includes `<stdlib.h>` and local `expat_external.h`.
- Many declarations are conditionally compiled based on macros such as `XML_ATTR_INFO`, `XML_DTD`, and `XML_GE`.
- Version macros at the end identify this vendored surface as Expat `2.7.3`.

## Integration points
- This is the principal integration boundary between application code and the Expat engine compiled from `xmlparse.c`, `xmltok.c`, and related implementation units.
- The handler typedefs define the inversion-of-control contract used by all parser clients.
- Feature APIs connect directly to compile-time configuration from the generated `expat_config.h`.
- Memory suite injection and external entity APIs are the main extension hooks for embedders with custom allocators or entity resolution policies.

## Risks
- The API is large and sequencing-sensitive; several setters silently become ineffective or return errors after parsing begins.
- Callback reentrancy and suspension semantics are subtle, especially around external entities and nested parser instances.
- Binary compatibility matters because many callback typedefs use `int` rather than `XML_Bool` for historic ABI reasons.
- In this CMake build, callers may assume support for DTD, namespaces, or general entities that the generated config actually disables.

## Test/build signals
- Build signal: successful compilation of client code against this header proves calling convention, typedef, and macro definitions are coherent.
- Functional signal: parser lifecycle tests, callback ordering tests, incremental parsing tests, and error-location tests all exercise this contract.
- Security signal: attack-protection setter coverage and hash-salt behavior are important validation points for hardened builds.

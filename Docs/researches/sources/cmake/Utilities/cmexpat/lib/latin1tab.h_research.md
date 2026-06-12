# Research: sources/cmake/Utilities/cmexpat/lib/latin1tab.h

## Purpose
This header is the Latin-1 upper-half classification fragment for Expat's byte tokenizer tables. It assigns XML name-start and name-character categories to bytes `0x80` through `0xFF` for single-byte Latin-1 processing paths.

## Important APIs/data structures
- A 128-entry table fragment for bytes `0x80` through `0xFF`.
- Uses `BT_OTHER`, `BT_NMSTRT`, and `BT_NAME` as the meaningful categories in this range.
- Encodes which high-bit Latin-1 bytes may legally begin or continue XML names under Expat's table-driven tokenizer.

## Control flow
- No standalone logic; runtime use is a direct byte-to-category lookup.
- Parser flow influenced by the table:
  - bytes marked `BT_NMSTRT` can start names
  - bytes marked `BT_NAME` can continue but not start names
  - bytes marked `BT_OTHER` are treated as non-name bytes.

## Dependencies
- Requires `BT_*` category definitions in the including context.
- Intended to be spliced into a larger table declaration rather than included as an independent header.

## Integration points
- Complements `asciitab.h` and `utf8tab.h` in Expat's lexical classification subsystem.
- Used when Expat tokenization operates over encodings with Latin-1-style single-byte interpretation.
- Supports XML name parsing for non-ASCII characters in that encoding family.

## Risks
- Character-class tables for non-ASCII ranges are specification-sensitive; an incorrect entry affects name validation globally for the encoding path.
- Fragment-style inclusion makes accidental standalone use a compile-time hazard.

## Test/build signals
- Build signal: tokenizer table assembly must succeed with the expected `BT_*` namespace.
- Functional signal: XML name parsing with Latin-1 high-bit characters is the direct behavioral coverage.
- Regression signal: internationalized tag or attribute-name tests in single-byte encodings would surface mistakes here.

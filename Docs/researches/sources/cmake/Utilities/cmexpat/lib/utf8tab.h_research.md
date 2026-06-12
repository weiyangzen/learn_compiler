# Research: sources/cmake/Utilities/cmexpat/lib/utf8tab.h

## Purpose
This header is the upper-half byte classification fragment for UTF-8 input. It tells Expat which high-bit bytes are UTF-8 trailing bytes, valid leading bytes for 2/3/4-byte sequences, forbidden non-XML bytes, or malformed lead values.

## Important APIs/data structures
- A table fragment covering bytes `0x80` through `0xFF`.
- Category values used:
  - `BT_TRAIL`
  - `BT_LEAD2`
  - `BT_LEAD3`
  - `BT_LEAD4`
  - `BT_NONXML`
  - `BT_MALFORM`
- The split near the top end is important:
  - `0xF0`-`0xF4` are valid 4-byte leads
  - `0xF5`-`0xF9` are `BT_NONXML`
  - `0xFE`-`0xFF` are `BT_MALFORM`.

## Control flow
- No direct code flow exists here.
- Runtime tokenizer flow is table-driven:
  - classify the first byte
  - choose UTF-8 decoding path length or reject the byte
  - downstream parser validates sequence structure using the class result.

## Dependencies
- Requires the including context to define `BT_*` symbols and wrap the fragment into an actual table.
- Meant to cooperate with ASCII-range tables such as `asciitab.h`.

## Integration points
- Central to UTF-8 tokenization in Expat's XML scanner.
- Works together with name tables and ASCII tables to cover the full byte space.
- The distinction between `BT_NONXML` and `BT_MALFORM` gives downstream code a way to separate forbidden XML code-space from impossible byte-sequence prefixes.

## Risks
- UTF-8 validation is security-sensitive; wrong classifications can lead to malformed-sequence acceptance or incorrect rejection of legal input.
- This is another fragment header, so include-order and inclusion context matter.

## Test/build signals
- Build signal: tokenizer table assembly with UTF-8 support enabled.
- Functional signal: parsing tests over valid and invalid UTF-8 sequences, especially 4-byte boundary cases and malformed `0xFE`/`0xFF`, directly cover this file's semantics.
- Security signal: fuzzing malformed UTF-8 is especially relevant because the table feeds the parser's fast rejection path.

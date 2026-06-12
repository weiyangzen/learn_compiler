# Research: sources/cmake/Utilities/cmexpat/lib/asciitab.h

## Purpose
This header is a table fragment that classifies the low 7-bit ASCII range into Expat token byte categories. It is part of the parser's fast path for turning raw bytes into semantic classes such as whitespace, name start, digit, delimiter, or invalid XML byte.

## Important APIs/data structures
- A 128-entry classification sequence for bytes `0x00` through `0x7F`.
- Values are Expat token categories like `BT_NONXML`, `BT_S`, `BT_LF`, `BT_CR`, `BT_NAME`, `BT_NMSTRT`, `BT_HEX`, `BT_LT`, `BT_GT`, `BT_AMP`, `BT_EXCL`, and others.
- The data is not declared as a standalone array here; it is intended for textual inclusion into a larger table definition in another source/header.

## Control flow
- No executable control flow exists in this file.
- Runtime parser flow uses the embedded table as an O(1) lookup:
  - read byte
  - index classification table
  - dispatch tokenizer logic based on returned `BT_*` class.
- Carriage return `0x0D` is classified as `BT_CR`, which is the key distinction from `iasciitab.h`.

## Dependencies
- Requires `BT_*` token category macros or enum values to be defined by the including context.
- Depends on include-by-fragment usage rather than normal standalone inclusion.

## Integration points
- Feeds Expat's byte-type tables used by `xmltok`-level tokenization.
- Works alongside `utf8tab.h`, `latin1tab.h`, `iasciitab.h`, and `nametab.h` to classify different byte ranges and character classes.
- The table encodes XML lexical rules directly, so parser state machines depend on it for correctness and speed.

## Risks
- Because this is a fragment rather than a self-contained declaration, it is easy to misuse outside its intended table-construction context.
- Any wrong category assignment would shift parser behavior globally, especially for names, whitespace normalization, and delimiter recognition.
- The table is optimized for performance, so semantic intent is compressed into dense symbolic entries rather than explanatory logic.

## Test/build signals
- Build signal: successful construction of the including tokenizer tables proves `BT_*` definitions and include order are correct.
- Functional signal: XML lexical tests around whitespace, names, digits, punctuation, and invalid control bytes implicitly validate this table.
- Regression signal: line-ending handling tests are sensitive because CR is given its own class here.

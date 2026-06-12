# Research: sources/cmake/Utilities/cmexpat/lib/xmltok_impl.h

## Purpose
`xmltok_impl.h` provides the shared byte-type enumeration and minimal compile-time support needed by the tokenizer implementation templates in `xmltok_impl.c` and the encoding-specific code in `xmltok.c`.

## Important APIs/Data Structures
- The central `enum` defines byte/tokenizer character classes such as:
  - invalid/non-XML classes: `BT_NONXML`, `BT_MALFORM`, `BT_TRAIL`
  - punctuation/significant delimiters: `BT_LT`, `BT_AMP`, `BT_GT`, `BT_QUOT`, `BT_APOS`, `BT_EQUALS`, `BT_SEMI`, `BT_NUM`, `BT_LPAR`, `BT_RPAR`, `BT_COMMA`, `BT_VERBAR`
  - whitespace/newline classes: `BT_S`, `BT_CR`, `BT_LF`
  - name-related classes: `BT_NMSTRT`, `BT_COLON`, `BT_HEX`, `BT_DIGIT`, `BT_NAME`, `BT_NONASCII`
  - UTF-8 or multibyte lead markers: `BT_LEAD2`, `BT_LEAD3`, `BT_LEAD4`
- Includes `<stddef.h>` for size-related definitions consumed by the implementation sources.

## Control Flow
- This header itself has no executable control flow. Its enum values are used as dispatch keys inside the scanner loops generated from `xmltok_impl.c`.
- The ordering and meaning of byte types matter because scanner macros in `xmltok.c` and `xmltok_impl.c` compare against specific `BT_*` values to decide whether to advance, reject, or return partial tokens.

## Dependencies
- Intended to be included by `xmltok.c` before `xmltok_impl.c` is instantiated.
- Works with encoding-specific lookup tables supplied by `asciitab.h`, `latin1tab.h`, and other table headers in the same Expat subsystem.

## Integration Points
- `struct normal_encoding.type[256]` in `xmltok.c` stores these enum values for direct byte classification.
- Unknown-encoding initialization in `xmltok.c` maps caller-provided character tables back onto these byte-type categories.
- Namespace and non-namespace tokenizers share the same byte-type vocabulary; only some table definitions vary.

## Risks
- The enum is an internal contract across multiple included files. Reordering values or changing meanings without updating the classification tables would break tokenization globally.
- The comments reveal a few overloaded semantics, such as `BT_RSQB`/`BT_LSQB` and multibyte trail handling, so superficial edits can misread how the scanner uses them.

## Test/Build Signals
- The header is intentionally small and foundational, which suggests most verification comes indirectly through tokenizer behavior rather than direct unit tests.
- Any build configuration that changes included classification tables or namespace handling still depends on this same enum, so it is high fan-out infrastructure despite low LOC.

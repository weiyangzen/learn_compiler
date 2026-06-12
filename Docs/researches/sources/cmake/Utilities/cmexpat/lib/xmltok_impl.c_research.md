# Research: sources/cmake/Utilities/cmexpat/lib/xmltok_impl.c

## Purpose
`xmltok_impl.c` contains the shared, macro-parameterized scanner implementation that `xmltok.c` instantiates for specific encoding families. It implements the tokenization rules for comments, declarations, processing instructions, names, literals, character/entity references, whitespace skipping, and source-position tracking.

## Important APIs/Data Structures
- The file is not compiled standalone; it is included from `xmltok.c` with macros like `PREFIX`, `MINBPC`, `BYTE_TYPE`, `CHAR_MATCHES`, `IS_NAME_CHAR`, and related helpers already defined.
- Major scanner helpers include:
  - `PREFIX(scanComment)`
  - `PREFIX(scanDecl)`
  - `PREFIX(checkPiTarget)`
  - scanner families for content/prolog/literals generated through the same macro environment
  - `PREFIX(charRefNumber)`
  - `PREFIX(predefinedEntityName)`
  - `PREFIX(nameMatchesAscii)`
  - `PREFIX(nameLength)`
  - `PREFIX(skipS)`
  - `PREFIX(updatePosition)`
- Macros such as `INVALID_CASES`, `CHECK_NAME_CASES`, and `CHECK_NMSTRT_CASES` encode recurring multibyte validation logic for all instantiated encodings.

## Control Flow
- Scanners are structured as byte-classification loops: inspect `BYTE_TYPE(enc, ptr)`, advance based on encoding width, and return the appropriate `XML_TOK_*` or partial/error token.
- Comment and declaration parsing validate exact delimiter sequencing (`<!-- ... -->`, `<!name`, `<![`), using `REQUIRE_CHAR(S)` to convert incomplete buffers into `XML_TOK_PARTIAL`.
- Processing-instruction handling special-cases the `xml` target through `checkPiTarget`, since `<?xml ...?>` must be classified as XML/text declaration instead of a generic PI.
- Character-reference parsing in `charRefNumber` accumulates decimal or hex digits until `;`, then defers final Unicode validity checks to `checkCharRefNumber()` from `xmltok.c`.
- Position tracking in `updatePosition` normalizes LF and CRLF behavior into line/column counters while accounting for multibyte characters as single columns.

## Dependencies
- Depends entirely on macro definitions and helper functions established by `xmltok.c`; the file has no independent public surface.
- Calls back into shared logic such as `checkCharRefNumber()`.
- Uses token constants and byte-type enums defined through `xmltok.h` and `xmltok_impl.h`.

## Integration Points
- `xmltok.c` includes this file one or more times to synthesize concrete scanner functions for normal encodings and size-optimized builds.
- The generated functions populate `ENCODING` vtables, so every parser tokenization request eventually passes through this logic.
- Namespace behavior is partly controlled outside this file by whether colon is classified as a name-start character in the instantiated encoding tables.

## Risks
- The include-based code-generation pattern is compact but hard to reason about locally; a change here affects every instantiated scanner variant.
- Correctness depends on a large set of caller-supplied macros being coherent. A mismatch between byte classifiers and multibyte predicates can create silent tokenization bugs.
- Incremental parsing edge cases are pervasive: partial multibyte characters, partial delimiters, and CR/LF normalization all rely on precise return codes.

## Test/Build Signals
- The file header explicitly states it may be included one to three times depending on `XML_MIN_SIZE`, which is a strong build-configuration signal.
- Many helpers return `XML_TOK_PARTIAL` or `XML_TOK_PARTIAL_CHAR`, so tokenizer tests should include chunk boundaries at nearly every delimiter and multibyte boundary.
- Because the logic is generated rather than compiled separately, build failures usually appear as errors in `xmltok.c` instantiations rather than this path directly.

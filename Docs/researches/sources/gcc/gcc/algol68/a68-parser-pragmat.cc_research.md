# Research: sources/gcc/gcc/algol68/a68-parser-pragmat.cc

## Purpose

`a68-parser-pragmat.cc` handles semantic processing of compiler pragmats after they have been captured by the scanner and attached to parse nodes. Its current focus is the `access` pragmat, which associates a module indicant with a source filename so module-related parser stages can locate external content.

## Important APIs and Data Structures

The file exposes:

- `parse_string_denotation(const char *p, char **str)`: parses an Algol 68 string literal from raw pragmat text into allocated memory,
- `handle_access_in_pragmat(NODE_T *p, const char *pragmat, size_t pos)`: parses `access MODULE in "filename"` and registers the mapping,
- `handle_pragmat(NODE_T *p)`: dispatches recognized pragmat commands on a single node,
- `a68_handle_pragmats(NODE_T *p)`: recursive whole-tree entry point.

Important supporting macros are:

- `SKIP_WHITESPACES`,
- `PARSE_WORD`.

The major external data structure is `A68_MODULE_FILES`, a global map updated by `handle_access_in_pragmat`. Parse-node fields `NPRAGMAT(p)` and `NPRAGMAT_TYPE(p)` carry the raw scanner-captured pragmat text and delimiter style.

## Control Flow

`a68_handle_pragmats` recursively descends the parse tree and calls `handle_pragmat` on every node.

`handle_pragmat` first checks whether the node actually carries a style-I (`PR ... PR`) or bold (`PRAGMAT ... PRAGMAT`) pragmat. If so, it loops over the pragmat text, repeatedly:

1. skipping leading whitespace,
2. skipping the opening delimiter text,
3. extracting the first command word,
4. dispatching by command name.

Recognized commands are:

- `access`: delegated to `handle_access_in_pragmat`,
- `include`: explicitly ignored here because the scanner already processed include pragmats before tokenization.

`handle_access_in_pragmat` parses the module name, requires the literal word `in`, parses a string denotation for the filename, normalizes the module name to upper case, rejects duplicate registrations, skips the closing delimiter, and stores duplicated strings in `A68_MODULE_FILES`.

Errors use `a68_error` or `a68_error_in_pragmat` with offsets back into the original pragmat text.

## Dependencies

This file depends on:

- `a68.h` for parse-node accessors, diagnostics, and the `A68_MODULE_FILES` map,
- GCC memory helpers such as `xmalloc` and `ggc_strdup`,
- C string/character utilities through `system.h` and `coretypes.h`,
- stack allocation via `alloca` from the GCC support headers.

Unlike the scanner, it does not inspect source files directly; it only consumes already captured pragmat payloads.

## Integration Points

The main integration point is the scanner. `a68-parser-scanner.cc` preserves pragmat text on nodes, handles `include` pragmats immediately, and leaves the rest for this file.

The module-access map populated here is an input to later module/packet handling elsewhere in the frontend. This file therefore links lightweight textual pragmat syntax to the semantic module-loading machinery.

Its tree walk is also phase-oriented: it expects the parse tree to exist already, but it does not require full mode or scope annotations.

## Risks

- The parser is intentionally narrow. Any new pragmat command needs explicit support or it will be rejected as unrecognized.
- `PARSE_WORD` only consumes alphabetic characters, so pragmat keywords or module names with other characters would not parse.
- `parse_string_denotation` allocates `2 * strlen(p)` bytes and uses an Algol 68 quoting convention with `'"` escapes. Changes to the string syntax would need coordinated scanner and pragmat updates.
- Duplicate `access` pragmats for the same module are hard errors; there is no later override rule.
- Delimiter skipping is based on `NPRAGMAT_TYPE(p)`. If the scanner attached malformed pragmat text or the wrong type, this file has little recovery logic.

## Test/Build Signals

Relevant signals include:

- valid `PR access MOD in "file" PR` and `PRAGMAT access ... PRAGMAT` forms should populate `A68_MODULE_FILES`,
- invalid module names, missing `in`, malformed strings, duplicate module registrations, and unknown pragmat commands should produce precise diagnostics,
- `include` pragmats should not be reprocessed here, confirming the scanner/semantic split is working as intended.

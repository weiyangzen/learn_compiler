# Research: sources/gcc/gcc/algol68/a68-low-strings.cc

## Purpose
This file implements STRING-specific lowering helpers: SKIP construction, concatenation, repetition, CHAR-to-STRING conversion, lexicographic comparison, and string-literal break processing.

## Important APIs/Data Structures
`a68_get_string_skip_tree()` lowers STRING SKIP via `a68_get_multiple_skip_tree(M_FLEX_ROW_CHAR)`.
`a68_string_concat(tree str1, tree str2)` synthesizes and caches a hidden top-level helper function that allocates and fills a concatenated UCS-4 buffer.
`a68_string_mult(tree str, tree factor)` builds repeated concatenation in a generated loop.
`a68_string_from_char(tree c)` allocates a one-element STRING.
`a68_string_cmp(tree s1, tree s2)` calls runtime helper `A68_LIBCALL_U32_CMP2`.
`a68_string_process_breaks(NODE_T *node, const char *str)` expands Algol 68 string break syntax into UTF-8 bytes.
The private `copy_string` helper emits an explicit loop over string elements using range-management primitives.

## Control Flow
Concatenation emits a reusable hidden function on first use, then returns a row descriptor built around the function result.
Repetition lowers into a serial range with an index loop and repeated `a68_string_concat` updates.
Break processing performs a two-pass parse: first compute output length, then allocate and fill the expanded string, including Unicode codepoint decoding inside `'(u....)'` and `'(U........)'` fragments.

## Dependencies
The file depends heavily on range-building helpers from `a68-low-ranges.cc`, multiple/row helpers from elsewhere in the front end, runtime libcalls from `a68-low-runtime.cc`, and Unicode conversion helpers such as `a68_u8_uctomb`.

## Integration Points
`a68-low-prelude.cc` delegates all STRING operators here.
`a68-low-units.cc` uses `a68_string_process_breaks` when lowering CHAR and STRING denotations.
The generated hidden helper functions are finalized through the normal lowering and cgraph path in `a68-low.cc`.

## Risks
The file duplicates string data eagerly and allocates through heap helpers, so performance and allocation pressure can grow quickly with repeated concatenation.
The Unicode break parser trusts scanner well-formedness and uses `gcc_assert`/`gcc_unreachable` for malformed internal states, so parser/runtime contract drift could become ICEs instead of user-friendly diagnostics.

## Test/Build Signals
String-break expansion emits an explicit scan error for invalid Unicode codepoints, which is the clearest local diagnostic signal.
Build/runtime validation comes from successful lowering of string literals, correct `U32_CMP2` linkage, and working concatenation/repetition behavior in generated code.


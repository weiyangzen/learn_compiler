# Research: sources/bison/src/uniqstr.h

Purpose
- Declares the `uniqstr` interned-string abstraction and the small API around it.

Important APIs/Data Structures
- Defines `typedef char const *uniqstr`.
- Declares `uniqstr_new`, `uniqstr_cmp`, `uniqstr_assert`, `uniqstr_concat`, `uniqstrs_new`, `uniqstrs_free`, and `uniqstrs_print`.
- Defines convenience macros `UNIQSTR_EQ` and `UNIQSTR_CONCAT`.

Control Flow
- The API assumes a lifecycle of table initialization, repeated interning and comparisons, and final teardown.
- `UNIQSTR_EQ` emphasizes pointer-identity equality rather than `strcmp`.

Dependencies
- Requires only `stdio.h` directly, but semantically depends on the implementation maintaining a live intern table.

Integration Points
- Widely used by symbol and scanner code to make textual identifiers cheap to compare and hash.

Risks
- The header makes pointer identity look trivial, but it is only valid for strings that have passed through the intern table.
- `uniqstr_cmp` documents an undefined address-based order beyond equality, so callers must not depend on stable ordering semantics.

Test/Build Signals
- Minimal build surface.
- Interface tests should validate equality, concatenation convenience, and the documented requirement to intern before comparing by identity.

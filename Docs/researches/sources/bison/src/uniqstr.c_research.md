# Research: sources/bison/src/uniqstr.c

Purpose
- Implements string interning for Bison so repeated textual identifiers can be compared by pointer equality and stored once.

Important APIs/Data Structures
- Owns a single hash table `uniqstrs_table`.
- Exposes `uniqstr_new`, `uniqstr_concat`, `uniqstr_assert`, `uniqstr_cmp`, `uniqstrs_new`, `uniqstrs_print`, and `uniqstrs_free`.
- Uses `uniqstr` as `char const *` pointers whose identity is significant.

Control Flow
- `uniqstrs_new` initializes the hash table with string-based hashing and comparison.
- `uniqstr_new` looks up an existing interned string and duplicates/inserts only on the first occurrence.
- `uniqstr_concat` builds a temporary concatenated buffer, interns it, and frees the temporary when an identical string already exists.
- `uniqstr_assert` validates that a pointer really belongs to the intern table and aborts otherwise.

Dependencies
- Includes `attribute.h`, `error.h`, `hash.h`, `quotearg.h`, and `stdarg.h`, plus `system.h` allocation helpers.

Integration Points
- The symbol table and scanners rely on `uniqstr` identity for fast hash keys, comparisons, and alias/type bookkeeping.
- `uniqstr_assert` is used defensively by subsystems that expect only interned tags.

Risks
- The subsystem is process-global and not namespaced, so callers must initialize it before first use and free it only after all dependent pointers are dead.
- Pointer-identity semantics are efficient but fragile if any caller bypasses interning.

Test/Build Signals
- Build is simple and isolated.
- Good tests cover deduplication, concatenation reuse, null ordering in `uniqstr_cmp`, and failure behavior for non-interned pointers passed to `uniqstr_assert`.

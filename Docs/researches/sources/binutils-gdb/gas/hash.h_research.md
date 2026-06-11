# Research: sources/binutils-gdb/gas/hash.h

Source group: `group-000210-a907ddc3f2ae`
Grouped report: `Docs/researches/groups/group-000210-a907ddc3f2ae_research.md`

## `sources/binutils-gdb/gas/hash.h`
Purpose: string-keyed hash-table tuple type and inline convenience wrappers.

Important symbols/configuration: `struct string_tuple { const char *key; intptr_t value; }`, `string_tuple_alloc`, lookup helpers (`str_hash_find`, `str_hash_find_int`, `str_hash_find_n`), deletion, insertion, and `str_htab_create`.

Dependencies/integration: relies on generic `htab_*` APIs and GAS allocators like `notes_calloc`, `XNEWVEC`.

Risks: values are stored as `intptr_t`, so pointer/integer reinterpretation is pervasive; `str_hash_find_n` allocates a temporary buffer for every lookup; keys are stored by pointer, not copied, except when callers explicitly duplicate.

Study notes: `str_htab_create()` hardcodes an initial size of 16 and `notes_calloc` allocation, matching GAS note-lifetime patterns.

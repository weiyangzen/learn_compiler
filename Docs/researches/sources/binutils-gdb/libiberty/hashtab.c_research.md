# Research: sources/binutils-gdb/libiberty/hashtab.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/hashtab.c`
- Purpose: expandable open-addressed hash table with deletion markers, custom allocators, string/pointer hash helpers, and traversal APIs.
- Important symbols/configuration: creation APIs `htab_create*`, lookup APIs `htab_find*` and `htab_find_slot*`, deletion APIs `htab_remove_elt*`/`htab_clear_slot`, maintenance APIs `htab_empty`, `htab_delete`, `htab_traverse*`, stats via `htab_collisions`. Uses prime-sized tables from `prime_tab`, primary/secondary probes `htab_mod` and `htab_mod_m2`, and sentinel entries `HTAB_EMPTY_ENTRY` / `HTAB_DELETED_ENTRY`.
- Dependencies/integration: depends on `hashtab.h` and libiberty allocator conventions; also exports `htab_hash_string`, `htab_eq_string`, and `iterative_hash` for general use.
- Risks/study notes: deletion uses tombstones, so performance depends on periodic expansion/rehash. The double-hashing math is optimized for 32-bit `hashval_t` when `UNSIGNED_64BIT_TYPE` exists; otherwise modulo division is used. Critical study points are occupancy thresholds and the `find_slot` contract around insertion vs no-insert.

# Research: sources/gcc/gcc/stringpool.cc

## Purpose
`stringpool.cc` owns GCC's global interned identifier pool. It allocates unique `IDENTIFIER_NODE`s and supporting extra hash nodes, integrates them with GCC garbage collection, and preserves/restores the pool across PCH operations.

## Important APIs/Data Structures
- Global tables `ident_hash` and `ident_hash_extra` are cpplib hash tables for identifiers and auxiliary entries.
- Public lookup APIs implemented here are `get_identifier`, `get_identifier_with_length`, and `maybe_get_identifier`.
- Initialization and stats helpers are `init_stringpool` and `stringpool_statistics`.
- Allocation helpers include `alloc_node`, `stringpool_ggc_alloc`, and `ggc_alloc_string`.
- GC/PCH support functions are `ggc_mark_stringpool`, `ggc_purge_stringpool`, `gt_pch_save_stringpool`, `gt_pch_fixup_stringpool`, and `gt_pch_restore_stringpool`.
- PCH snapshot state is carried in `string_pool_data` and `string_pool_data_extra`.

## Control Flow
- `init_stringpool` destroys any existing tables, creates fresh cpplib hash tables, and installs custom node/subobject allocators backed by GGC.
- Lookup functions call `ht_lookup`; `get_identifier*` insert on miss, while `maybe_get_identifier` probes without insertion.
- GC support walks both tables, marks reachable tree or extra nodes, and later purges unmarked entries from the live hashes.
- PCH save copies raw hash entries into GC-managed snapshot structs; restore loads those arrays back into newly created hash tables with `ht_load`.

## Dependencies
- Uses GCC tree internals (`tree.h`) because primary nodes are `IDENTIFIER_NODE`s.
- Uses cpplib hash-table primitives from `cpplib.h`.
- Depends on GCC garbage collection and PCH note hooks (`ggc_alloc_atomic`, `gt_pch_note_object`, `ggc_marked_p`, `gt-stringpool.h`).

## Integration Points
- Frontends and the middle end use `get_identifier*` pervasively to canonicalize names.
- The string pool is a GC root only during selected phases, so `ggc_mark_stringpool` and `ggc_purge_stringpool` integrate with GCC's collector schedule.
- PCH support makes the pool stable across serialized compiler state, which is essential for identifier identity.

## Risks
- The subsystem is global and mutable. Reinitializing it is explicitly not idempotent because identifiers carry state beyond their spelling.
- Identity depends on correct GGC and PCH handling; a broken mark/purge or restore path would corrupt canonical identifier sharing.
- `ident_hash_extra` has separate lifetime and marking logic, so partial maintenance can desynchronize the two tables.

## Test/Build Signals
- The file includes generated GC metadata (`gt-stringpool.h`), which indicates hard build-time coupling to GCC's gengtype pipeline.
- Identifier canonicalization bugs usually surface broadly during parsing, name lookup, or PCH use, so bootstrap and PCH tests are the meaningful validation signals.
- `stringpool_statistics` and cpplib hash stats provide operational diagnostics when debugging performance or leakage.

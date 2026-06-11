# Research: sources/binutils-gdb/bfd/genlink.h

Source group: `group-000138-fc4b3fd35d25`
Grouped report: `Docs/researches/groups/group-000138-fc4b3fd35d25_research.md`

## `sources/binutils-gdb/bfd/genlink.h`
- Purpose: internal header for BFD’s generic linker layer. It exposes the generic-linker hash entry/table types and thin helper macros.
- Important symbols/config:
  - `struct generic_link_hash_entry`: wraps `bfd_link_hash_entry` and adds `written` plus original `asymbol *sym`.
  - `struct generic_link_hash_table`: thin wrapper around `bfd_link_hash_table`.
  - Helper macros: `_bfd_generic_link_hash_lookup`, `_bfd_generic_link_hash_traverse`, `_bfd_generic_hash_table`, `_bfd_generic_link_get_symbols`, `_bfd_generic_link_get_symcount`.
- Dependencies:
  - Relies on types from generic BFD linker headers.
- Integration role:
  - Gives a few internal consumers access to the generic linker’s derived hash-table type without exposing more of linker internals than necessary.
- Risks:
  - The header itself says it is incomplete; callers should not assume it is the full generic-linker API surface.
  - Several helpers are macros with type casts, so misuse can hide signature mismatches.
- Study notes:
  - This is a structural interface header, not an implementation file.
  - Useful mainly when tracing how generic linker state is stored on top of `bfd_link_hash_table`.

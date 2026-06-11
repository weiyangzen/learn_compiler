# Research: sources/binutils-gdb/gdb/dwarf2/index-common.c

Source group: `group-000298-7fb4471b2dcb`
Grouped report: `Docs/researches/groups/group-000298-7fb4471b2dcb_research.md`

## `sources/binutils-gdb/gdb/dwarf2/index-common.c`
- Purpose: shared hashing helpers for both reading and writing index formats.
- Important symbols:
  - `mapped_index_string_hash(int index_version, const void *p)`: GDB index string hash; lowercases only for version `>= 5`.
  - `dwarf5_djb_hash(const char *)` and overload for `std::string_view`: DWARF-5 `.debug_names` hash.
- Dependencies: `c_tolower`, `hashval_t`, and fixed-width integer types from the included header stack.
- Integration role: stabilizes on-disk hash semantics independent of any generic symbol hash macro changes elsewhere in GDB.
- Risks:
  - Both DWARF-5 hash functions explicitly ignore UTF-8 case-folding correctness; non-ASCII names may hash non-compliantly.
- Study notes: `mapped_index_string_hash` is intentionally version-sensitive because index v5 canonicalizes case differently.

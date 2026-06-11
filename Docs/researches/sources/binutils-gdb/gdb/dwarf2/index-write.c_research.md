# Research: sources/binutils-gdb/gdb/dwarf2/index-write.c

Source group: `group-000298-7fb4471b2dcb`
Grouped report: `Docs/researches/groups/group-000298-7fb4471b2dcb_research.md`

## `sources/binutils-gdb/gdb/dwarf2/index-write.c`
- Purpose: full DWARF index writer for both legacy `.gdb-index` and DWARF-5 `.debug_names`/`.debug_str`, plus the `save gdb-index` CLI command and a self-test.
- Important symbols:
  - `data_buf`: append/write abstraction for binary section construction, with ULEB128 and endian-aware integer emission.
  - `mapped_symtab` / `symtab_index_entry`: deduplicating hash table for `.gdb-index` symbol-to-CU mappings, with deterministic re-sort to make output stable across thread counts.
  - `write_hash_table`, `write_address_map`, `write_shortcuts_table`, `write_gdbindex_1`: `.gdb-index` serialization pipeline.
  - `debug_names`: DWARF-5 name index builder, including abbreviation synthesis, entry pool construction, parent offset patching, and `.debug_str` augmentation via `debug_str_lookup`.
  - `index_wip_file`: temp-file + rename wrapper for crash-safe output.
  - Top-level `write_dwarf_index(...)`: validates prerequisites, chooses format, emits main and optional DWZ side index files.
  - CLI path: `save_gdb_index_command`, option parsing for `-dwarf-5`, completer, `INIT_GDB_FILE(dwarf_index_write)`.
- Dependencies: cooked index infrastructure, CU/type-unit metadata, DWZ support, address maps, DWARF tag helpers, Ada name encoding, option/CLI framework, file utilities, endian helpers, and selftest infrastructure.
- Integration role:
  - Consumes `dwarf2_per_bfd->index_table->index_for_writing()` as the canonical cooked symbol source.
  - Produces either cacheable/build-id-keyed files or user-requested files via `save gdb-index`.
  - Handles split DWARF/DWZ and foreign type units, with stricter support in `.debug_names` than `.gdb-index`.
- Risks:
  - `.gdb-index` generation hard-fails on foreign/skeletonless type units; users must switch to DWARF-5 output for such inputs.
  - Many correctness assumptions are enforced by `gdb_assert`, so malformed internal state may abort in debug builds rather than degrade gracefully.
  - `debug_names::index_key_hasher` hashes only `tag`, `flags`, and `lang`, omitting `kind` and `has_parent`; equality still disambiguates, so correctness is preserved, but collision rate can grow.
  - `file_write` error string `"couldn't data write to file"` looks malformed, suggesting long-lived copy text debt.
- Study notes:
  - Output determinism is a repeated design goal: symbol buckets are sorted, hash tables rebuilt, CU lists ordered, and `.debug_names` name buckets sorted by CU/DIE/flags.
  - `.debug_names` intentionally writes `bucket_count = 0`; comment says GDB does not use the standard hash table because canonicalization is broken.
  - Self-test only covers size overflow handling in `write_gdbindex_1`, not semantic output validation.

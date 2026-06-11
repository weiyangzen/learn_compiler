# Research: sources/binutils-gdb/gdb/dwarf2/cooked-index-shard.c

Source group: `group-000296-24ba53704bf4`
Grouped report: `Docs/researches/groups/group-000296-24ba53704bf4_research.md`

## `sources/binutils-gdb/gdb/dwarf2/cooked-index-shard.c`
Purpose: builds and finalizes one shard of the cooked DWARF index, including canonicalization, parent fixups, Ada synthetic scope reconstruction, sorting, and main-symbol selection. Important symbols: `cooked_index_shard::add`, `create`, `finalize`, `find`, `handle_gnat_encoded_entry`, `language_may_use_plain_main`, and the name-pointer dedup hash used to reuse canonicalization results. Dependencies: language-specific canonicalizers (`cp_canonicalize_string`, `c_canonicalize_name`, `ada_decode`), parent maps, hash tables, and shard-local name storage. Integration role: each worker produces a shard; finalization converts raw entries into searchable sorted results and determines shard-local `main`. Risks/study notes: Ada has two different handling modes depending on whether GNAT emitted hierarchical DWARF; synthetic linkage entries are added post-pass; “main” detection is conservative to avoid `.gdb_index` language-unknown false positives.

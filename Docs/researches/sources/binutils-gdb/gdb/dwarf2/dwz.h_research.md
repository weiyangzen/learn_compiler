# Research: sources/binutils-gdb/gdb/dwarf2/dwz.h

Source group: `group-000297-b183c41e273d`
Grouped report: `Docs/researches/groups/group-000297-b183c41e273d_research.md`

## `sources/binutils-gdb/gdb/dwarf2/dwz.h`
Purpose: declares the `dwz_file` wrapper around a supplementary DWARF file. Important symbols: static `read_dwz_file`, `filename`, section members (`abbrev`, `info`, `str`, `line`, `macro`, `gdb_index`, `debug_names`, `types`), `dwz_bfd`, `index_cache_res`, and `read_string`. Dependencies: BFD wrappers, index-cache, section metadata. Integration role: lightweight holder attached to per-BFD state after discovery/opening. Risks: consumers assume referenced sections were already read if the file exists; `read_string` throws on missing/invalid `.debug_str` offsets. Study notes: unlike `dwo_file`, this is primarily an already-open supplementary file with eagerly loaded relevant sections.

# Research: sources/binutils-gdb/gdb/dwarf2/cooked-index-shard.h

Source group: `group-000296-24ba53704bf4`
Grouped report: `Docs/researches/groups/group-000296-24ba53704bf4_research.md`

## `sources/binutils-gdb/gdb/dwarf2/cooked-index-shard.h`
Purpose: declaration of shard-level cooked index storage and lookup. Important symbols: `cooked_index_shard`, `add`, `install_addrmap`, `all_entries`, `find`, `lookup`, `finalize`, `m_entries`, `m_addrmap`, and `m_names`. Dependencies: cooked-index entries, fixed/mutable addrmaps, obstacks, string interning, and parent maps. Integration role: shard is the independently produced/searchable portion of the global cooked index, enabling parallel index construction. Risks/study notes: ownership is obstack-based; `finalize` is a one-shot transformation step and required before sorted lookup is valid; `lookup` only works if an addrmap was installed.

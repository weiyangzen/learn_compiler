# Research: sources/binutils-gdb/gdb/dwarf2/parent-map.h

Source group: `group-000299-2710c2f58ca8`
Grouped report: `Docs/researches/groups/group-000299-2710c2f58ca8_research.md`

## `sources/binutils-gdb/gdb/dwarf2/parent-map.h`
- Purpose: defines immutable/mutable maps from DIE byte ranges to parent `cooked_index_entry` objects, used to recover containing scopes for deferred DIEs.
- Important symbols/configuration: `parent_map`, `parent_map::addr_type`, `form_addr`, `add_entry`, `find`, `to_fixed`; `parent_map_map` for owning many fixed maps and supporting thread-safe lookup.
- Dependencies: built on `addrmap_mutable`/`addrmap_fixed`, obstacks, and `cooked_index_entry`.
- Integration role: supports cooked-index name reconstruction when definitions/specifications appear outside lexical parent scope in raw DWARF. `parent_map_map` converts mutable maps into fixed maps because splay-tree-based mutable maps are not safe for concurrent reads.
- Risks: uses pointer-as-address encoding for DIE locations (`form_addr`), so validity depends on stable section-buffer addresses; incorrect range coverage would mis-parent symbols and therefore corrupt qualified-name reconstruction.
- Study notes: the comment’s `X::method` example is the design motivation. The fixed-map conversion is the concurrency-critical detail.

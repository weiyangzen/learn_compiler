# Research: sources/binutils-gdb/gdb/dwarf2/cooked-index.c

Source group: `group-000296-24ba53704bf4`
Grouped report: `Docs/researches/groups/group-000296-24ba53704bf4_research.md`

## `sources/binutils-gdb/gdb/dwarf2/cooked-index.c`
Purpose: top-level cooked-index implementation that owns shards, exposes lookup/search APIs, coordinates finalization/cache writing, and registers maintenance/exit hooks. Important symbols: `cooked_index::start_reading`, `wait`, `set_contents`, `lookup`, `find`, `get_main`, `dump`, `active_vectors`, and `wait_for_index_cache`. Dependencies: worker state machine, task-group parallel finalization, observer hooks, quick-symbol integration, and addrmap lookup. Integration role: this is the concrete DWARF scanner/index object installed into `per_bfd->index_table` and used by quick symbol queries. Risks/study notes: `set_contents` deliberately defers cache-writing task submission until after finalization to avoid thread-pool livelock; destruction waits for cache completion; `get_main` has nuanced precedence between explicit `IS_MAIN` and implicit plain `"main"` entries.

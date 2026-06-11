# Research: sources/binutils-gdb/gdb/dwarf2/cooked-index.h

Source group: `group-000296-24ba53704bf4`
Grouped report: `Docs/researches/groups/group-000296-24ba53704bf4_research.md`

## `sources/binutils-gdb/gdb/dwarf2/cooked-index.h`
Purpose: public declaration of the cooked DWARF index and its `quick_symbol_functions` adapter. Important symbols: `cooked_index`, `range`, `find`, `lookup`, `get_addrmaps`, `get_main_name`, `wait_completely`, and `cooked_index_functions` overrides like `search`, `find_symbol_by_address`, `compute_main_name`, `dump`. Dependencies: DWARF scanner base classes, quick-symbol API, addrmaps, parent maps, worker/shard types, and range chaining. Integration role: defines the main asynchronous DWARF-index abstraction used by the rest of GDB to answer “quick” symbol queries before full expansion. Risks/study notes: API semantics depend on internal staged readiness (`MAIN_AVAILABLE` for addrmaps/main, `FINALIZED` for name lookup); callers that only need main-name computation intentionally avoid waiting for full finalization.

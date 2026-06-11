# Research: sources/binutils-gdb/gdb/dwarf2/cooked-indexer.h

Source group: `group-000297-b183c41e273d`
Grouped report: `Docs/researches/groups/group-000297-b183c41e273d_research.md`

## `sources/binutils-gdb/gdb/dwarf2/cooked-indexer.h`
Purpose: declares the per-CU cooked-index builder. Important symbols: class `cooked_indexer`, public `make_index`, and private helpers `check_bounds`, `ensure_cu_exists`, `index_dies`, `scan_attributes`, `index_imported_unit`, `recurse`; state fields `m_index_storage`, `m_language`, `m_die_range_map`. Dependencies: `cooked-index-entry.h`, `parent-map.h`, DWARF type declarations, and `std::variant` for parent tracking (`const cooked_index_entry *` vs deferred address token). Integration role: defines the contract used by worker code that owns shared storage/readers. Risks: API is pointer-heavy and assumes caller lifetime discipline for readers, entries, and storage; `scan_attributes` has many out-parameters, so call-site correctness matters. Study notes: the `variant` parent parameter is central to how parent scope resolution is postponed across CU/reference boundaries.

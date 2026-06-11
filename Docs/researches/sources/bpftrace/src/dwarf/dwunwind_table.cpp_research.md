# Research: sources/bpftrace/src/dwarf/dwunwind_table.cpp

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/dwarf/dwunwind_table.cpp`
- Purpose: encodes unwind offset mappings into a compact binary-tree table optimized for lower-bound style lookup in eBPF.
- Important symbols/configuration: key/value/pointer encoders `enc_rel_key`, `enc_rel_ptr`, `enc_rel_leaf_ptr`, `enc_value`; recursive builder `build_recurse()`; public `dwunwind_build_table()`.
- Dependencies/integration: consumed by `DWARFUnwind::read_eh_frame()` to compress file-offset to unwind-entry mappings into bounded chunks.
- Risks: custom binary encoding is dense and nontrivial; max encodable table size/offset/value ranges are hardcoded; correctness relies on tree-shape invariants and reverse-order assembly.
- Study notes: tables are built back-to-front to compute forward pointers, then reversed at the end; there are three leaf formats, including an “unmarked” rightmost leaf optimization.

# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/disassemble.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/disassemble.py`
- Purpose: implements DAP `disassemble`, enriching raw disassembly with labels and source/line metadata.
- Important symbols/config: `_BlockTracker` caches symbol labels per PC by walking blocks/superblocks and inspecting `SYMBOL_LOC_LABEL`; `disassemble()` uses selected frame architecture if possible, otherwise inferior architecture, and returns instruction bytes via `read_memory`.
- Dependencies/integration/risks: depends on `gdb.block_for_pc`, `gdb.find_pc_line`, `gdb.selected_inferior`, and `.sources.make_source`; instruction slicing is done after requesting `instructionOffset + instructionCount`, so large offsets increase work, and label resolution is single-valued even if multiple symbols share an address.

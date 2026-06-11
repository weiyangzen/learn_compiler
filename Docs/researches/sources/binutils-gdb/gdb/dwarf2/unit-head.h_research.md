# Research: sources/binutils-gdb/gdb/dwarf2/unit-head.h

Source group: `group-000300-6fc1465fc754`
Grouped report: `Docs/researches/groups/group-000300-6fc1465fc754_research.md`

## `sources/binutils-gdb/gdb/dwarf2/unit-head.h`
- Purpose: declares the normalized in-memory representation of a DWARF unit header and the unit-header parsing entrypoints.
- Important symbols: `unit_head` stores version, addr/offset sizing, abbrev offset, unit type, first-DIE offset, section offset, TU type offset, and DWARF5 signature/dwo-id; helpers include `get_length_with_initial`, `offset_in_unit_p`, `read_offset`, and `read_address`.
- Dependencies: depends on DWARF core constants, LEB helpers, and typed offsets.
- Integration role: shared contract between raw header parsing and higher-level CU/TU readers.
- Risks: many fields are only valid in specific unit kinds; callers must already know whether they are parsing compile vs type sections via `ruh_kind`.
- Study notes: this structure is a parsed header, not a persistent cache object; it feeds later construction of `dwarf2_per_cu` / live CU state.

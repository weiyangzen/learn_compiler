# Research: sources/bpftrace/cmake/FindLibOpcodes.cmake

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/cmake/FindLibOpcodes.cmake`
- Purpose: Finds GNU `libopcodes` and headers.
- Important symbols/configuration: `LIBOPCODES_INCLUDE_DIRS`, `LIBOPCODES_LIBRARIES`.
- Dependencies/integration: Paired with `LibBfd` for disassembly support.
- Risks and study notes: No API signature probing here; that happens in `FindLibBfd.cmake`.

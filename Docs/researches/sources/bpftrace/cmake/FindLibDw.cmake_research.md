# Research: sources/bpftrace/cmake/FindLibDw.cmake

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/cmake/FindLibDw.cmake`
- Purpose: Finds `libdw`/`libdwfl`.
- Important symbols/configuration: `LIBDW_INCLUDE_DIRS`, `LIBDW_LIBRARIES`.
- Dependencies/integration: Enables optional DWARF-related features.
- Risks and study notes: Searches common `elfutils` suffixes; plain presence finder only.

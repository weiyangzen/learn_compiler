# Research: sources/bpftrace/cmake/FindLibZ.cmake

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/cmake/FindLibZ.cmake`
- Purpose: Finds static `libz.a`.
- Important symbols/configuration: `LIBZ_LIBRARIES`.
- Dependencies/integration: Used for static linking of other libraries.
- Risks and study notes: Static-only lookup can fail on systems with only shared zlib dev packages.

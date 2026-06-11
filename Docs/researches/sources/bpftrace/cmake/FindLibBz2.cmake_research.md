# Research: sources/bpftrace/cmake/FindLibBz2.cmake

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/cmake/FindLibBz2.cmake`
- Purpose: Finds static `libbz2.a`.
- Important symbols/configuration: `LIBBZ2_LIBRARIES`.
- Dependencies/integration: Likely used by static-linking dependency chains elsewhere.
- Risks and study notes: Static-only lookup means dynamic-only systems will fail this finder.

# Research: sources/bpftrace/cmake/FindGMock.cmake

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/cmake/FindGMock.cmake`
- Purpose: Custom finder for Google Mock libraries and headers.
- Important symbols/configuration: `GMOCK_INCLUDE_DIRS`, `GMOCK_LIBRARIES`, `GMOCK_MAIN_LIBRARIES`, `GMOCK_MSVC_SEARCH`, helper functions `_gmock_find_library()` and `_gmock_append_debugs()`.
- Dependencies/integration: Test-only build support.
- Risks and study notes: Includes MSVC-specific library naming/layout logic; outputs debug/optimized tuples when debug libs exist.

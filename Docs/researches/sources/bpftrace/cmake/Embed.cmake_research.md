# Research: sources/bpftrace/cmake/Embed.cmake

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/cmake/Embed.cmake`
- Purpose: CMake helper to embed source files as generated headers.
- Important symbols/configuration: `embed(NAME SOURCE ...)`, `xxd -i` generation, secondary generation through `EmbedRun.cmake` and `Embed.tmpl`.
- Dependencies/integration: Build-time asset embedding pipeline.
- Risks and study notes: Uses build-directory intermediates; any namespace/template assumptions live outside this snippet in `Embed.tmpl`.

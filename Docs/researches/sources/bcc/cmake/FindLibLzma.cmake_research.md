# Research: sources/bcc/cmake/FindLibLzma.cmake

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/cmake/FindLibLzma.cmake`
- Purpose: locate `liblzma` and turn on related support.
- Important symbols/deps: `LIBLZMA_INCLUDE_DIRS`, `LIBLZMA_LIBRARIES`, `LIBLZMA_FOUND`; defines `HAVE_LIBLZMA` when found.
- Integration/risk/study: straightforward optional dependency hook; like other find modules, assumes standard library layout plus env overrides.

# Research: sources/binutils-gdb/gdb/features/alpha.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/alpha.xml`
Purpose: top-level Alpha target description that includes `alpha-core.xml`. Important symbols/config: `<target version="1.0">` with `xi:include`. Dependencies/integration: entry point for generation of the compiled description in `alpha.c`. Risks/study: this file is intentionally thin; the real ABI content lives in the included feature XML.

# Research: sources/binutils-gdb/zlib/treebuild.xml

Source group: `group-000673-7331ecb4d131`
Grouped report: `Docs/researches/groups/group-000673-7331ecb4d131_research.md`

## `sources/binutils-gdb/zlib/treebuild.xml`
- Purpose: declarative package/build manifest listing zlib library metadata, install headers, source files, and per-source header dependencies.
- Important symbols/configuration: `<package name="zlib" version="1.3.1">`, one `<library>` with `dlversion`/`dlname`, public headers `zlib.h` and `zconf.h`, and explicit `<source>` entries with `<depend>` elements.
- Dependencies/integration: consumed by the OS/400 build script to discover sources and rebuild triggers; also documents the internal source/header graph for core deflate/inflate compilation units.
- Risks/study notes: manifest is incomplete for the whole repository subset and only covers core library sources, not tests/examples/ports; build tooling that scrapes it is format-sensitive.

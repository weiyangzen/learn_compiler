# Research: sources/binutils-gdb/gold/testsuite/plugin_final_layout.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_final_layout.cc`
Purpose: source for plugin-driven section ordering. It places `bar`, `baz`, and `foo` into explicit `.text.*`/`.text.hot.*` sections, with `main()` trivial; integration is that a plugin should reorder them as `foo`, `bar`, `baz` despite default hot-text grouping. Risk/study: section names embed mangled symbol names intentionally.

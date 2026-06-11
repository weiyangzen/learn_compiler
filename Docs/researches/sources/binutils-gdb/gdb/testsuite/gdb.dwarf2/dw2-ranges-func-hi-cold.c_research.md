# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ranges-func-hi-cold.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ranges-func-hi-cold.c`
- Purpose: source substrate for a non-contiguous function-range testcase where `foo` and `foo_cold` are merged into one logical function and `bar` sits between them.
- Important symbols/configuration: `volatile int e`; labels `foo_label{,2,3}`, `bar_label`, `foo_cold_label{,2}`, `baz_label`, `main_label{,2}`; `foo` conditionally calls `foo_cold`.
- Dependencies/integration: intended for a companion DWARF assembler or post-processing step that rewrites ranges so `foo` spans disjoint code regions.
- Risks/study notes: specifically targets address-range caching bugs where low/high bounds alone are insufficient to identify ownership.

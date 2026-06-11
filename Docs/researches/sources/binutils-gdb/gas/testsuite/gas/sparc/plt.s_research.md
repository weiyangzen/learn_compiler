# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/plt.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/plt.s`
Purpose: PLT relocation coverage for 32-bit SPARC. Important symbols/config: `call foo`, `call bar + 4`, `%r_plt32(foo)`, `%r_plt32(bar + 4)`, plus `.uaword`. Dependencies/integration: tests both call-site relocations and explicit PLT reloc expressions in data. Risks/study notes: addends on PLT relocations are the interesting edge.

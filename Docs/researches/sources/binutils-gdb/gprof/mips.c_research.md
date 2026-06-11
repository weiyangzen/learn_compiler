# Research: sources/binutils-gdb/gprof/mips.c

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/mips.c`
Purpose: MIPS static call scanner.

Important symbols: `mips_find_call` recognizes `jal` and `jalr`; direct `jal` targets are resolved to symbols, while `jalr` records an arc to a synthetic `<indirect child>` symbol initialized once.

Dependencies/integration: same scanner pipeline as other arches; depends on BFD word reads and the shared symbol/call-graph machinery.

Risks/study notes: target reconstruction for `jal` uses the current PC high bits; correctness follows standard MIPS encoding assumptions. All indirect calls are collapsed into one synthetic child.

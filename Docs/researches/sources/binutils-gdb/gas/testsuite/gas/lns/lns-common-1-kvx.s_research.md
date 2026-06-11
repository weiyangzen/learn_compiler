# Research: sources/binutils-gdb/gas/testsuite/gas/lns/lns-common-1-kvx.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/lns/lns-common-1-kvx.s`
Purpose: KVX version of the common debug-line directive test. Important symbols/config: repeated `.loc` directives interleaved with `nop` and `;;`. Dependencies/integration: checks that KVX packet syntax does not interfere with DWARF line-state emission. Risks/study notes: compare against generic and IA-64 variants to isolate target-dependent line advance behavior.

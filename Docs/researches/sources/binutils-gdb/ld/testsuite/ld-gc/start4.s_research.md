# Research: sources/binutils-gdb/ld/testsuite/ld-gc/start4.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-gc/start4.s`
Purpose: `_start` references `foo_xx` and `__start_xx/__stop_xx`; section `xx` appears twice with `unique` IDs. It checks GC behavior for SHF_LINK_ORDER/unique-section start-stop synthesis without COMDAT.

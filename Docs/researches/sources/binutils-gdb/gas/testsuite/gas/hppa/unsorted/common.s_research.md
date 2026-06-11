# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/common.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/common.s`
Minimal HPPA symbol-definition test covering `.code`, `.data`, `.long`, and `.comm` with `text_symbol`, `data_symbol`, and `common_symbol`. It depends only on `external_symbol` being unresolved/external and exercises relocation emission plus common-symbol handling; the main risk is assembler/linker disagreement on section placement or `.comm` semantics.

# Research: sources/binutils-gdb/gold/testsuite/arm_cortex_a8_local_reloc.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_cortex_a8_local_reloc.s`
Similar multi-section local branch setup, but with a plain `b.w .Lfunc` that still requires inter-section relocation processing. It helps distinguish purely local codegen from relocation-aware branch handling.

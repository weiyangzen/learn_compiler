# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/data-reloc-global-rel.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/data-reloc-global-rel.s`
C6x data-relocation corpus using global symbols and relative/addend forms, but omitting some full-width cases present in the non-`-rel` variant. It emits `.word/.short/.byte` references to globals like `s80000000`, `sffffffff`, `s0`, `sffff8000`, `sffffff80` with addends/subtractions. Integration checks linker handling of data relocations in “relocatable/relative” scenarios. Risk/study: narrow-width relocations here are intentional overflow boundary probes.

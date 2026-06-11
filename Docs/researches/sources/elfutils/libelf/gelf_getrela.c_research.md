# Research: sources/elfutils/libelf/gelf_getrela.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_getrela.c`
Same pattern as `gelf_getrel.c`, but for `ELF_T_RELA` and with `r_addend` copied as well. It is the generic reader for relocation entries with explicit addends. Risks and integration are identical: bounds/type validation plus 32-bit bitfield repacking.

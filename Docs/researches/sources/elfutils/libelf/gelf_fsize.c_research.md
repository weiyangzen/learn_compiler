# Research: sources/elfutils/libelf/gelf_fsize.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_fsize.c`
Defines `__libelf_type_sizes[class][type]`, the master table of external-record sizes for every `Elf_Type` and class, then exposes `gelf_fsize()`. It depends on `exttypes.h`-generated `Ext_*` structs and `ELFW2(FSZ_*)` constants; it validates `elf`, `version == EV_CURRENT`, and `type < ELF_T_NUM`, then multiplies by `count`. Integration-wise many readers/writers and `nlist` use this for record sizing; study the table because it is the canonical mapping for generic translation. Risk: it indexes `elf->class - 1` without validating class range.

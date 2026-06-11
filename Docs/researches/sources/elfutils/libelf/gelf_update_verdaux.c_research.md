# Research: sources/elfutils/libelf/gelf_update_verdaux.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_update_verdaux.c`
Writes a `GElf_Verdaux` record into `ELF_T_VDEF` data at a byte offset. It validates offset range before type, asserts class-independent layout, then memcpy-writes under the ELF write lock and marks the section dirty. Integration-wise this is a raw byte-offset editor for version-definition aux records.

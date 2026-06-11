# Research: sources/elfutils/libelf/gelf_update_rel.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_update_rel.c`
Writes one `GElf_Rel` back into `ELF_T_REL` data. The 32-bit path checks that `r_offset` and the packed symbol/type portions of `r_info` fit, rebuilds `ELF32_R_INFO`, and stores; the 64-bit path writes directly. This is the update-side mirror of `gelf_getrel`, with the same critical packing constraints.

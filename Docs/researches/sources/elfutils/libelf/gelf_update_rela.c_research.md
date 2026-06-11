# Research: sources/elfutils/libelf/gelf_update_rela.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_update_rela.c`
Writes one `GElf_Rela` into `ELF_T_RELA` data. It adds signed-range validation for `r_addend` on the 32-bit path, then rebuilds `ELF32_R_INFO`, stores fields, and marks the section dirty; 64-bit writes are direct. Study note: relocation updates are among the APIs most sensitive to silent truncation, so these explicit guards matter.

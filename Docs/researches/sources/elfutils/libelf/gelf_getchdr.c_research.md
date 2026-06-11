# Research: sources/elfutils/libelf/gelf_getchdr.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_getchdr.c`
Generic accessor for section compression headers. It validates `scn` and `dest`, then dispatches to `elf32_getchdr`/`elf64_getchdr`; 32-bit results are widened manually, 64-bit results are copied wholesale. Integration-wise this exposes SHF_COMPRESSED metadata through the GElf API; study it alongside fallback `Elf32_Chdr`/`Elf64_Chdr` definitions in `libelf.h`.

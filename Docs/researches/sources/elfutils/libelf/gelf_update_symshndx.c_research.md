# Research: sources/elfutils/libelf/gelf_update_symshndx.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_update_symshndx.c`
Updates a symbol-table entry and its optional extended-section-index word in tandem. It validates `symdata` type, trusts the caller that `symdata` and `shndxdata` belong to the same ELF, locks once, validates/obtains the optional `Elf32_Word` slot, performs the same class-specific symbol write as `gelf_update_sym`, stores `srcshndx` if present, and marks the symbol section dirty. Risk/study note: there is no cross-check that the companion section actually is `SHT_SYMTAB_SHNDX`.

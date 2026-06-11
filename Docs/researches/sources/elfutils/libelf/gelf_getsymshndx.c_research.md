# Research: sources/elfutils/libelf/gelf_getsymshndx.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_getsymshndx.c`
Combined accessor for a symbol-table entry and its optional extended section index (`SHT_SYMTAB_SHNDX`) companion data. It validates `symdata` as `ELF_T_SYM` and optional `shndxdata` as `ELF_T_WORD`, locks once, reads the extra index if present, then performs the same symbol widening logic as `gelf_getsym`. Integration role is handling symbols whose real section index does not fit in `st_shndx`; study it together with `elf_scnshndx` from the public API.

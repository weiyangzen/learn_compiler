# Research: sources/elfutils/libelf/gelf_getehdr.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_getehdr.c`
Implements the generic ELF-header reader plus internal locked helper `__gelf_getehdr_rdlock`. It validates `elf->kind`, asserts the `ehdr` pointer lives at the same offset in both internal 32/64 layouts, errors with `ELF_E_WRONG_ORDER_EHDR` if no header exists yet, then widens `Elf32_Ehdr` field-by-field or memcpy-copies `Elf64_Ehdr`. This is a key bridge from internal descriptor state to public `GElf_Ehdr`; study the locked helper because other code can call it without relocking.

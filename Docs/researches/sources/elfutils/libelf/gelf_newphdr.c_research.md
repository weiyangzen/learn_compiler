# Research: sources/elfutils/libelf/gelf_newphdr.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_newphdr.c`
Generic wrapper for creating a program-header table on an existing ELF descriptor. It dispatches on `elf->class` to `elf32_newphdr`/`elf64_newphdr`. Risk: unlike many other APIs it does not null-check `elf` before dereferencing it.

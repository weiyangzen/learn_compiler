# Research: sources/elfutils/libelf/gelf_newehdr.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_newehdr.c`
Generic constructor wrapper for a new ELF header. It dispatches purely on the passed `class`, calling `elf32_newehdr` for `ELFCLASS32` and `elf64_newehdr` otherwise. Risk/study note: there is no explicit validation of `elf` or `class`, so invalid classes fall into the 64-bit path and error handling is delegated to the backend.

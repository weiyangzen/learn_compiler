# Research: sources/elfutils/libelf/gelf_checksum.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_checksum.c`
Tiny dispatcher for `gelf_checksum(Elf*)`. It returns `-1` on null and otherwise calls `elf32_checksum` or `elf64_checksum` through `INTUSE` based solely on `elf->class`. Risk: there is no `elf->kind` validation here, so correctness depends on upstream callers or backend routines rejecting bad descriptors.

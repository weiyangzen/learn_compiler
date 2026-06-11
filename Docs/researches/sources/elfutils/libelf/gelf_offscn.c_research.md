# Research: sources/elfutils/libelf/gelf_offscn.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_offscn.c`
Generic “section by file offset” wrapper. For 32-bit ELF it validates that `GElf_Off` fits in `Elf32_Off`, otherwise sets `ELF_E_INVALID_OFFSET`; then it dispatches to the class-specific backend. Risk/study note: it dereferences `elf->class` without a null check, so callers must supply a valid descriptor.

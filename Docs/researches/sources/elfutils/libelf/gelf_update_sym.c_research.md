# Research: sources/elfutils/libelf/gelf_update_sym.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_update_sym.c`
Writes one `GElf_Sym` into `ELF_T_SYM` data. The implementation validates type, write-locks, range-checks `st_value` and `st_size` for 32-bit narrowing, copies fields while preserving `st_info` layout semantics, or directly writes `Elf64_Sym`, then marks the section dirty. This is a core symbol-table mutation API.

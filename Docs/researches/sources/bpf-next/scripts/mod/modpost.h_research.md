# Research: sources/bpf-next/scripts/mod/modpost.h

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/mod/modpost.h`
Shared ABI/header for modpost helpers: selects 32/64-bit ELF typedefs from generated `elfconfig.h`, provides endian-swapping and unaligned-access helpers, and defines `buffer`, `module`, and `elf_info`. It is the contract between `modpost.c`, `file2alias.c`, `sumversion.c`, and `symsearch.c`; correctness depends on `target_is_big_endian/host_is_big_endian` being set before data access.

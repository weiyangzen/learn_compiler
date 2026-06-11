# Research: sources/bpf-next/scripts/insert-sys-cert.c

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/insert-sys-cert.c`
Purpose: patch a built `vmlinux` ELF in place by writing certificate bytes into kernel symbols `system_extra_cert`, `system_extra_cert_used`, and `system_certificate_list_size`. Important symbols/functions: ELF class selection via `CURRENT_ELFCLASS`, `endianness()`, symbol lookup via `get_symbol_table()/find_elf_symbol()/get_symbol_from_table()`, fallback map parsing via `get_symbol_from_map()`, and file access via `map_file()`/`read_file()`. Dependencies are libc, `mmap`, and ELF headers; integration role is post-link kernel signing/certificate injection. Risks/study notes: `System.map` parsing uses `strstr()` and fixed `LINE_SIZE`, symbol offset checks are minimal, `get_offset_from_address()` uses `addr <= end` on section bounds, and the tool rewrites binaries directly with little rollback support.

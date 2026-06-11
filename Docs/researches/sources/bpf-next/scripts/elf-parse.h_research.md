# Research: sources/bpf-next/scripts/elf-parse.h

Source group: `group-004185-cff8d419c085`
Grouped report: `Docs/researches/groups/group-004185-cff8d419c085_research.md`

## `sources/bpf-next/scripts/elf-parse.h`
- Purpose: declares the ELF parsing abstraction and supplies inline accessor helpers for 32-bit/64-bit ELF structures across both endiannesses.
- Important symbols/configuration: union wrappers `Elf_Ehdr`, `Elf_Shdr`, `Elf_Sym`, `Elf_Rela`; `struct elf_funcs` dispatch table; macro-generated accessors for ELF headers/sections/symbols/relocations; endian read/write helpers using `tools/be_byteshift.h` and `tools/le_byteshift.h`.
- Dependencies: system `<elf.h>` plus kernel tools byte-shift helpers.
- Integration role: isolates higher-level code from direct `Elf32_*` vs `Elf64_*` branching and raw unaligned-endian handling.
- Risks and study notes: there are duplicate `SHDR_WORD` macro definitions in the header; function-pointer dispatch depends on prior `elf_map()`/`elf_parse()` initialization of the global `elf_parser`.

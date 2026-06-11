# Research: sources/binutils-gdb/ld/ldelfgen.h

Source group: `group-000495-acfe2d456b92`
Grouped report: `Docs/researches/groups/group-000495-acfe2d456b92_research.md`

## `sources/binutils-gdb/ld/ldelfgen.h`
- Purpose: declarations for shared ELF generation helpers.
- Important symbols: `ldelf_map_segments`, CTF timing/query helpers, and strtab/dynsym callbacks.
- Dependencies: forward-declares `elf_internal_sym`, `elf_strtab_hash`, `ctf_dict` instead of pulling large headers into users.
- Integration role: lightweight bridge between generic linker/emulation code and ELF-common implementation.
- Risks: none visible beyond phase sensitivity of the declared callbacks.
- Study notes: header shows CTF linkage is designed as callback-style cooperation with per-target code.

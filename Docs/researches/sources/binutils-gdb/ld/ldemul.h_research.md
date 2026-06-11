# Research: sources/binutils-gdb/ld/ldemul.h

Source group: `group-000495-acfe2d456b92`
Grouped report: `Docs/researches/groups/group-000495-acfe2d456b92_research.md`

## `sources/binutils-gdb/ld/ldemul.h`
- Purpose: interface and vtable definition for linker emulation backends.
- Important symbols: `ld_emulation_xfer_type` with hooks spanning parse, file handling, section/orphan placement, allocation, output arch, option parsing, version patterns, map-file text, CTF, and alternate start-symbol lookup; exported wrapper APIs mirror those hooks.
- Dependencies: depends on many linker core forward declarations and BFD structures, especially `bfd_link_hash_entry`, `search_dirs`, statement/input structs, `bfd_elf_version_expr`, `elf_internal_sym`, `elf_strtab_hash`, `ctf_dict`.
- Integration role: formalizes the plugin-like ABI between the generic linker core and emulation-specific code.
- Risks: the hook table is large and partially optional, so backend omissions change behavior via defaults rather than compile-time failures; header contains duplicate `finish_default` declaration, which is harmless in C but a maintenance smell.
- Study notes: comments document subtle semantics, such as `emit_ctf_early` deciding whether later string-table examination callbacks will happen at all.

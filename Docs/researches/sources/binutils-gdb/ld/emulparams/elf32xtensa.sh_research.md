# Research: sources/binutils-gdb/ld/emulparams/elf32xtensa.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32xtensa.sh`
Purpose: Xtensa ELF configuration. Key config: undefined default output chosen elsewhere, shared/PIE/combreloc, text-embedded PLT, custom `.got.loc`, exception table/desc sections, `.lit4` handling, and fixed zero-VMA `.xt.*` metadata sections. Dependencies/integration: Xtensa backend plus ELF template. Risks/study: `OUTPUT_FORMAT=undefined` means callers/emulation code must set or derive the actual endianness elsewhere.

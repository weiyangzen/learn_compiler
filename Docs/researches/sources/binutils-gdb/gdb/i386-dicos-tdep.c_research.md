# Research: sources/binutils-gdb/gdb/i386-dicos-tdep.c

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/i386-dicos-tdep.c`
- Purpose: minimal OSABI binding for DICOS on i386.
- Important symbols: `i386_dicos_init_abi` delegates entirely to `dicos_init_abi`; `i386_dicos_osabi_sniffer` recognizes DICOS ELF load modules by target name and a 36-byte load-module header.
- ABI/configuration: sniffer only accepts `elf32-i386` and uses `dicos_load_module_p(abfd, 36)` as the discriminator.
- Dependencies/integration: depends on generic DICOS support (`dicos-tdep.h`) and GDB OSABI registration hooks.
- Risks: detection is intentionally narrow and format-specific; if DICOS binaries vary from the expected header size, OSABI identification will fail.
- Study notes: this file contributes identification/registration only, not architecture mechanics.

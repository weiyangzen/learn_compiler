# Research: sources/binutils-gdb/ld/emulparams/elf64_sparc.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64_sparc.sh`
Purpose: 64-bit SPARC ELF baseline. Key config: shared/PIE generation, text start `0x100000`, page sizes, `NOP`, `NO_SMALL_DATA=yes`, native/libpath detection with Linux `LIBPATH_SUFFIX=64`. Dependencies/integration: base for FreeBSD/Solaris variants. Risks/study: host/target matching strips `64` and `v7/v8/v9`, which is subtle native-detection logic.

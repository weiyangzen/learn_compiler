# Research: sources/binutils-gdb/ld/emulparams/elf32mb_linux.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32mb_linux.sh`
Purpose: Big-endian MicroBlaze Linux ELF configuration. Key config: text/nonpaged start addresses, page sizes, `ARCH=microblaze`, shared/PIE generation, `NO_SMALL_DATA=yes`, `SEPARATE_GOTPLT` expression, `NOP=0x80000000`. Dependencies/integration: Linux userland MicroBlaze baseline. Risks/study: output format string is the big-endian variant.

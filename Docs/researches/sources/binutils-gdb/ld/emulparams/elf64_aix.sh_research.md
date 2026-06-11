# Research: sources/binutils-gdb/ld/emulparams/elf64_aix.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64_aix.sh`
Purpose: IA-64 AIX ELF configuration. Key config: 64-bit ELF, AIX-specific output format, large text/data addresses, shared-script generation, IA-64 bundle NOP, `.IA_64.pltoff`/unwind/opd sections, and custom `LIB_PATH`. Dependencies/integration: ELF-on-AIX style target with special library paths. Risks/study: unlike most AIX files, this is ELF rather than XCOFF.

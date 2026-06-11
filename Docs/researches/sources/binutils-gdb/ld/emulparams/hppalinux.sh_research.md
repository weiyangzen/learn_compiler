# Research: sources/binutils-gdb/ld/emulparams/hppalinux.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/hppalinux.sh`
Purpose: HPPA Linux 32-bit ELF configuration. Key config: 32-bit Linux format, conditional segment-alignment logic for `-N`, `DATA_SECTION_ALIGNMENT`, PA unwind section, `$global$` symbol, shared/PIE generation, `EXTRA_EM_FILE=hppaelf`. Dependencies/integration: primary HPPA Linux userland script policy. Risks/study: segment-alignment expressions mirror hppa64linux and are easy to break.

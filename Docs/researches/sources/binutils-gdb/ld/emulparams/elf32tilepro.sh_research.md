# Research: sources/binutils-gdb/ld/emulparams/elf32tilepro.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32tilepro.sh`
Purpose: TILEPro ELF configuration. Key config: allows external `OUTPUT_FORMAT` override, shared/PIE/combreloc, no small data, interrupt vector sections, 64-byte alignment, `SEPARATE_GOTPLT=8`. Dependencies/integration: close cousin of TILE-Gx settings. Risks/study: the optional external `OUTPUT_FORMAT` override is unusual and may affect callers.

# Research: sources/binutils-gdb/ld/emulparams/avr1.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/avr1.sh`
Purpose: AVR architecture class 1 linker parameters. Key config: embedded ELF, `ARCH=avr:1`, flash/data sizes, `DATA_ORIGIN=0x800060`, `DATA_LENGTH=0`, EEPROM/fuse/lock/signature region lengths, `EXTRA_EM_FILE=avrelf`. Dependencies/integration: one of many memory-map-only AVR variants using the same template/backend. Risks/study: AVR differentiation is primarily through memory geometry, not script/template changes.

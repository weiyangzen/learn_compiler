# Research: sources/binutils-gdb/ld/emulparams/avrxmega1.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/avrxmega1.sh`
Purpose: AVR XMEGA1 parameters. Key config: `ARCH=avr:101`, large flash, `DATA_ORIGIN=0x802000`, standard AVR XMEGA fuse/EEPROM sizes. Dependencies/integration: xmega-specific memory map via `avrelf`. Risks/study: note the 0x802000 RAM origin.

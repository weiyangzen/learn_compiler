# Research: sources/binutils-gdb/ld/emulparams/avr51.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/avr51.sh`
Purpose: AVR class 51 parameters. Key config: `TEXT_LENGTH=128K`, `DATA_ORIGIN=0x800100`, `DATA_LENGTH=0xff00`, shifting RAM window relative to earlier AVR classes. Dependencies/integration: same template. Risks/study: RAM origin shift is likely ABI/device-specific and easy to miss.

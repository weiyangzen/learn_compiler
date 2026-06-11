# Research: sources/binutils-gdb/ld/emulparams/avr6.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/avr6.sh`
Purpose: AVR class 6 parameters. Key config: `TEXT_LENGTH=1024K`, `DATA_ORIGIN=0x800200`, `DATA_LENGTH=0xfe00`. Dependencies/integration: high-capacity AVR layout. Risks/study: largest flash variant in this block; offset changes likely match device register gaps.

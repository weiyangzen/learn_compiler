# Research: sources/binutils-gdb/ld/emulparams/avr2.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/avr2.sh`
Purpose: AVR class 2 parameters. Key config: same AVR template with `ARCH=avr:2`, `TEXT_LENGTH=8K`, nonzero `DATA_LENGTH=0xffa0`. Dependencies/integration: variant of `avrelf` backend. Risks/study: careful comparison of data origin/length across AVR files matters for device mapping.

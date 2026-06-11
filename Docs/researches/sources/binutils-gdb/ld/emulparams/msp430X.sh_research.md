# Research: sources/binutils-gdb/ld/emulparams/msp430X.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/msp430X.sh`
Purpose: MSP430X extended-memory wrapper. Key config: sources `msp430elf.sh`, changes `ARCH=MSP430x43`, ROM/RAM sizes and stack. Dependencies/integration: extended-memory variant over common MSP430 template. Risks/study: architecture string capitalization differs from many other files.

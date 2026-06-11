# Research: sources/binutils-gdb/ld/emulparams/avrxmega3.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/avrxmega3.sh`
Purpose: AVR XMEGA3 parameters. Key config: `ARCH=avr:103`, `RODATA_PM_OFFSET=0x8000`, otherwise same large-xmega memory shape. Dependencies/integration: common AVR backend. Risks/study: rodata-in-program-memory handling differs from neighboring XMEGA variants.

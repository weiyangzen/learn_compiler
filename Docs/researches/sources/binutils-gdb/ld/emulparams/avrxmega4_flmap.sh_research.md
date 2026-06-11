# Research: sources/binutils-gdb/ld/emulparams/avrxmega4_flmap.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/avrxmega4_flmap.sh`
Purpose: AVR XMEGA4 explicit FLMAP variant. Key config: copied base plus `HAVE_FLMAP=1`, rodata mapping parameters, `RODATA_FLASH_START=96K`, `FLMAP_MASK=0x3`. Dependencies/integration: separate self-contained variant. Risks/study: manual duplication carries maintenance risk.

# Research: sources/binutils-gdb/ld/emulparams/avrxmega2_flmap.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/avrxmega2_flmap.sh`
Purpose: AVR XMEGA2 explicit flash-mapping variant. Key config: duplicates `avrxmega2.sh` then adds `HAVE_FLMAP=1`, rodata VMA/length/offset, flash start, and `FLMAP_MASK=0x1`. Dependencies/integration: intentionally self-contained copy plus FLMAP extensions. Risks/study: duplication means base changes must be kept in sync manually, which the comment explicitly hints at.

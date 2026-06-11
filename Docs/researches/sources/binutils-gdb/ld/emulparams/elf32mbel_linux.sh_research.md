# Research: sources/binutils-gdb/ld/emulparams/elf32mbel_linux.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32mbel_linux.sh`
Purpose: Little-endian MicroBlaze Linux ELF configuration. Key config: same as BE file but LE output format and fixed `SEPARATE_GOTPLT=12`. Dependencies/integration: LE counterpart. Risks/study: slight difference between expression vs constant GOTPLT sizing across BE/LE files is worth noting.

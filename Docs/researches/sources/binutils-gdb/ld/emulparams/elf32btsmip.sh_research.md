# Research: sources/binutils-gdb/ld/emulparams/elf32btsmip.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32btsmip.sh`
Purpose: Traditional-ABI big-endian MIPS variant. Key config: sources `elf32bmip.sh`, changes formats to traditional names, unsets `DATA_ADDR`, zeroes `SHLIB_TEXT_START_ADDR`, sets `ENTRY=__start`, and rearranges `.got.plt`/`.plt` proximity by reusing `INITIAL_READWRITE_SECTIONS`. Dependencies/integration: targets microMIPS/ADDIUPC constraint per comment. Risks/study: section ordering tweaks are subtle but necessary for instruction-range limits.

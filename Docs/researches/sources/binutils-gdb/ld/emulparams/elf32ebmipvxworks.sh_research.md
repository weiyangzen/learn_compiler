# Research: sources/binutils-gdb/ld/emulparams/elf32ebmipvxworks.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32ebmipvxworks.sh`
Purpose: VxWorks big-endian MIPS configuration. Key config: sources `elf32bmip.sh`, changes formats to VxWorks names, splits `.rdata` into RO/RW placements, unsets `_gp` logic, shared-text start, text dynamic, and data addr, then sources `vxworks.sh`. Dependencies/integration: adapts generic MIPS ELF to VxWorks’s library/content expectations. Risks/study: `.rdata` dual placement is a notable VxWorks quirk.

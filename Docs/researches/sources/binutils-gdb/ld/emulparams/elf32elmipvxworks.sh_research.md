# Research: sources/binutils-gdb/ld/emulparams/elf32elmipvxworks.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32elmipvxworks.sh`
Purpose: VxWorks little-endian MIPS configuration. Key config: sources `elf32bmip.sh`, switches to LE VxWorks formats, unsets MIPS GOT symbol logic/data addr/shared text, then sources `vxworks.sh`. Dependencies/integration: same VxWorks policy as BE variant with LE default. Risks/study: starts from big-endian base then overrides format strings.

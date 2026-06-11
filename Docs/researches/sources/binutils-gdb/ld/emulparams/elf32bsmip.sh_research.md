# Research: sources/binutils-gdb/ld/emulparams/elf32bsmip.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32bsmip.sh`
Purpose: Big-endian MIPS IRIX-style wrapper with entry symbol. Key config: sources `elf32bmip.sh`, sets `ENTRY=__start`, `EXTRA_EM_FILE=irix`. Dependencies/integration: small IRIX-oriented specialization of 32-bit big-endian MIPS. Risks/study: only two assignments, but both are ABI-relevant.

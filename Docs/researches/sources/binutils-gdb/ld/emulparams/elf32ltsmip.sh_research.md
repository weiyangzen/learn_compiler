# Research: sources/binutils-gdb/ld/emulparams/elf32ltsmip.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32ltsmip.sh`
Purpose: Traditional little-endian MIPS wrapper. Key config: sources `elf32btsmip.sh`, sets output format to `elf32-tradlittlemips`. Dependencies/integration: LE counterpart of traditional big-endian MIPS. Risks/study: inherits section-ordering quirks from trad BE base.

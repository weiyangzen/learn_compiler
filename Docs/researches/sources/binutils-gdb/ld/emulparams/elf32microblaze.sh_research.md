# Research: sources/binutils-gdb/ld/emulparams/elf32microblaze.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32microblaze.sh`
Purpose: Embedded MicroBlaze ELF baseline. Key config: script `elfmicroblaze`, big/little output formats, nonpaged text start, alignment, `MAXPAGESIZE=4`, `ARCH=microblaze`, `EMBEDDED=yes`, `NOP=0x80000000`. Dependencies/integration: base for LE wrapper. Risks/study: many stack/data ideas are commented out, indicating template defaults are relied on.

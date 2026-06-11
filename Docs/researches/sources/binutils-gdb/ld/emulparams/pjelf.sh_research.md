# Research: sources/binutils-gdb/ld/emulparams/pjelf.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/pjelf.sh`
Purpose: PJ generic ELF configuration. Key config: generic template, text start `0x1000000`, page size constant, `ARCH=pj`, `NO_REL_RELOCS=yes`. Dependencies/integration: simple ELF target. Risks/study: no extra emulation beyond `genelf`.

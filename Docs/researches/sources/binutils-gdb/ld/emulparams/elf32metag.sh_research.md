# Research: sources/binutils-gdb/ld/emulparams/elf32metag.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32metag.sh`
Purpose: MetaG ELF userland configuration. Key config: shared/PIE, text start `0x10005000`, page sizes, `ENTRY=__start`, `NOP`, `EXTRA_EM_FILE=metagelf`, underscore labels, and fixed `.core_*`/`.internal_memory` sections when relocating. Dependencies/integration: combines generic ELF with MetaG memory-bank placement. Risks/study: special fixed-address sections are only emitted in relocating mode.

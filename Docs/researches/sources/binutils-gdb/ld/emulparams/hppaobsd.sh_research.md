# Research: sources/binutils-gdb/ld/emulparams/hppaobsd.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/hppaobsd.sh`
Purpose: OpenBSD HPPA wrapper. Key config: sources `hppanbsd.sh`, changes output format to `elf32-hppa`, lowers text/page sizes to `0x1000`, resets max page size. Dependencies/integration: OpenBSD-specific address/layout tweak over NetBSD-derived base. Risks/study: layering is non-obvious.

# Research: sources/binutils-gdb/ld/emulparams/armelf_fbsd.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/armelf_fbsd.sh`
Purpose: FreeBSD ARM variant. Key config: sources `armelf.sh` and `elf_fbsd.sh`, moves `TEXT_START_ADDR` to `0x10000`, sets `TARGET2_TYPE=got-rel`, unsets embedded stack/embedded mode, keeps PIE generation. Dependencies/integration: combines ARM baseline with FreeBSD interpreter path. Risks/study: unsetting `STACK_ADDR`/`EMBEDDED` is a substantive mode switch from bare-metal assumptions.

# Research: sources/binutils-gdb/ld/emulparams/armelfb.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/armelfb.sh`
Purpose: Big-endian ARM embedded wrapper. Key config: sources `armelf.sh`, overrides `OUTPUT_FORMAT` to `elf32-bigarm`. Dependencies/integration: endian-only specialization. Risks/study: inherited `BIG_OUTPUT_FORMAT`/`LITTLE_OUTPUT_FORMAT` already exist; this file changes the default only.

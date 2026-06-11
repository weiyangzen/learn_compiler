# Research: sources/binutils-gdb/ld/emulparams/aarch64elf32b.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/aarch64elf32b.sh`
Purpose: Big-endian ILP32 wrapper. Key config: sources `aarch64elf32.sh` then overrides `OUTPUT_FORMAT` to `elf32-bigaarch64`. Dependencies/integration: minimal specialization layer. Risks/study: only the primary output format changes here; other endian-sensitive defaults remain inherited.

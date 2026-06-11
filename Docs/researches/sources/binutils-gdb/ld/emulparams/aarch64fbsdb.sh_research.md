# Research: sources/binutils-gdb/ld/emulparams/aarch64fbsdb.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/aarch64fbsdb.sh`
Purpose: Big-endian FreeBSD AArch64 wrapper. Key config: sources `aarch64fbsd.sh`, overrides `OUTPUT_FORMAT` to `elf64-bigaarch64`. Dependencies/integration: endian specialization only. Risks/study: verify downstream tools actually support this format; the file itself adds no further policy.

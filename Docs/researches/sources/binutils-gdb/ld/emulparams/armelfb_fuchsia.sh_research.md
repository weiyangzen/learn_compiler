# Research: sources/binutils-gdb/ld/emulparams/armelfb_fuchsia.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/armelfb_fuchsia.sh`
Purpose: Big-endian Fuchsia ARM wrapper. Key config: sources `armelf_fuchsia.sh`, sets `OUTPUT_FORMAT` to `$BIG_OUTPUT_FORMAT`. Dependencies/integration: endian override only. Risks/study: depends on prior file having correctly defined `BIG_OUTPUT_FORMAT`.

# Research: sources/binutils-gdb/ld/emulparams/dt-relr.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/dt-relr.sh`
Purpose: Adds `-z pack-relative-relocs` / `-z nopack-relative-relocs` support and marks emulation as `HAVE_DT_RELR=yes`. Important symbols: help/parser fragments mutating `link_info.enable_dt_relr`. Dependencies/integration: sourced by ELF emulations that opt into DT_RELR packing support. Risks/study: command-line exposure is opt-in per emulation via `source_sh`, not global.

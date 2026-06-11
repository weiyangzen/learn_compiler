# Research: sources/binutils-gdb/ld/emulparams/x86-64-level.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/x86-64-level.sh`
Purpose: Adds `-z x86-64-baseline` and `-z x86-64-v[234]` options. Important symbols: parser/help fragments setting `params.isa_level`, with validation via `strtoul`. Dependencies/integration: x86-family generated emulation code. Risks/study: invalid levels fatal-error immediately.

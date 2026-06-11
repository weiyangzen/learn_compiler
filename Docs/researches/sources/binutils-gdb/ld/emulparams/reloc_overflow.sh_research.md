# Research: sources/binutils-gdb/ld/emulparams/reloc_overflow.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/reloc_overflow.sh`
Purpose: Adds `-z noreloc-overflow` CLI option. Important symbols: help/parser fragments setting `params.no_reloc_overflow_check = true`. Dependencies/integration: sourced by emulations that expose overflow suppression. Risks/study: only a disabling flag is provided here.

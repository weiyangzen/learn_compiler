# Research: sources/binutils-gdb/ld/emulparams/sframe-info.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/sframe-info.sh`
Purpose: Adds `--discard-sframe` long option and marks `SFRAME_INFO=yes`. Important symbols: parser/help fragments setting `link_info.discard_sframe`. Dependencies/integration: sourced by emulations exposing SFrame section handling. Risks/study: this is long-option based, unlike many `-z` fragments.

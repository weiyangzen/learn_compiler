# Research: sources/binutils-gdb/ld/emulparams/x86-64-level-report.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/x86-64-level-report.sh`
Purpose: Adds `-z isa-level-report=` option for x86-64. Important symbols: parser/help fragments setting `params.isa_level_report` to none/all/needed/used. Dependencies/integration: paired with `x86-64-level.sh` in x86 emulations. Risks/study: `all` is implemented as a bitwise OR of needed and used.

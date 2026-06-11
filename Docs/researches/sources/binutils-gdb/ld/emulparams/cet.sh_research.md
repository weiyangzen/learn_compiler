# Research: sources/binutils-gdb/ld/emulparams/cet.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/cet.sh`
Purpose: Adds x86 CET-related `-z` options (`ibtplt`, `ibt`, `shstk`, `cet-report=`). Important symbols: parser/help fragments updating `params.ibtplt`, `params.ibt`, `params.shstk`, and `params.cet_report`. Dependencies/integration: sourced by x86 emulations to splice CLI support into generated code. Risks/study: report modes combine bitflags; behavior defaults are elsewhere.

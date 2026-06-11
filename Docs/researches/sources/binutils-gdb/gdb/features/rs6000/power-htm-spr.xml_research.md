# Research: sources/binutils-gdb/gdb/features/rs6000/power-htm-spr.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power-htm-spr.xml`
HTM transactional-status SPR feature with `tfhar`, `texasr`, and `tfiar`, all non-save-restore. These are specialized POWER8 transaction status registers, not general core state. Risk/study point: their debugging value is high but semantic meaning is entirely architecture-specific, so register presence alone is not self-explanatory.

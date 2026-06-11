# Research: sources/binutils-gdb/gas/config/tc-d30v.h

Source group: `group-000180-4fc1be20d1b3`
Grouped report: `Docs/researches/groups/group-000180-4fc1be20d1b3_research.md`

## `sources/binutils-gdb/gas/config/tc-d30v.h`
- Purpose: target glue for D30V.
- Important symbols/config: big-endian ELF32 D30V, `d30v_symbol_chars` exposing `-` so `->` / `<-` separators parse correctly, `MD_PCREL_FROM_SECTION`, `LOCAL_LABELS_FB`, `WORKING_DOT_WORD`.
- Integration role: installs cleanup/start-line/label/cons-align hooks, plus `TC_START_LABEL` to flush pending VLIW state when labels are seen.
- Risks/study notes: many generic assembler events are redirected into D30V-specific flushing/alignment logic, so front-end sequencing is part of correctness.

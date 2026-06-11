# Research: sources/bpftrace/src/ast/passes/field_analyser.h

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/field_analyser.h`
- Purpose: public declaration for the field-analysis pass.
- Important symbols: `CreateFieldAnalyserPass()`.
- Dependencies/integration: pipeline surface only; downstream passes rely on its side effects on `BPFtrace` type-resolution sets.
- Risks/study notes: none in the header itself.

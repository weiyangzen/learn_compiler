# Research: sources/bpf-next/arch/sh/include/asm/atomic-grb.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/include/asm/atomic-grb.h`
Purpose: GUSA-rb implementation of SH atomic ops using special restartable sequences around loads/stores. Key symbols: macro-generated `arch_atomic_{add,sub,and,or,xor}` plus return/fetch variants. Dependencies/integration: selected by `CONFIG_GUSA_RB`. Risks/study notes: correctness depends on the unusual r15-based GUSA protocol; no explicit barrier beyond the sequence semantics is added here.

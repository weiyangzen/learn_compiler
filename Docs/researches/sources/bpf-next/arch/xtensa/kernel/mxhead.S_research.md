# Research: sources/bpf-next/arch/xtensa/kernel/mxhead.S

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/mxhead.S`
Purpose: secondary reset vector bootstrap. Key symbols: `_SecondaryResetVector`, local `_SetupOCD`, optional MMU init, jump to `_startup` with null boot params. Integration role: non-boot CPUs re-enter the common startup path. Risks/study notes: intentionally minimal; depends on shared `_startup` invariants.

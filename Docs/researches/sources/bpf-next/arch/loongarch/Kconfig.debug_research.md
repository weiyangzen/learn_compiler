# Research: sources/bpf-next/arch/loongarch/Kconfig.debug

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/loongarch/Kconfig.debug`
Purpose: debug-time unwinder selection. Key items: offers `UNWINDER_GUESS`, `UNWINDER_PROLOGUE`, and `UNWINDER_ORC`, with ORC depending on `HAVE_OBJTOOL`. Integration: determines stack unwinding strategy for panics, perf, procfs, and lockdep. Risks/study: tradeoff is accuracy vs memory/tooling support.

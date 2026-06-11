# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-context-chk-gpr.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-context-chk-gpr.c`
Purpose: same TM signal-frame validation pattern for non-volatile GPRs `r14-r31`. Important symbols: `gprs[]` payload halves and `signal_usr1()` comparing `ucp` vs `ucp->uc_link`. Integration role: confirms kernel presents checkpointed GPRs in the primary signal context and speculative GPRs in linked TM context. Risks/study notes: failure messages print unsigned longs, so negative speculative test values appear wrapped.

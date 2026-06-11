# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-resched-dscr.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-resched-dscr.c`
Purpose: validates DSCR preservation across TM reschedule aborts. It writes `dscr1`, starts+suspends a transaction, spins until doomed, then records DSCR and TEXASR; only aborts with `TM_CAUSE_RESCHED` are accepted for evaluation. Dependencies: `eat_cpu()` from `../pmu/lib.h`, `tm.h`, and raw SPR numbers. Integration role: specifically targets kernel context-switch save/restore of DSCR in suspended transactions. Risks/study notes: loop retries until it sees a reschedule abort, so runtime depends on scheduler behavior.

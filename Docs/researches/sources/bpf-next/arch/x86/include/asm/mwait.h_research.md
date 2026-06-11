# Research: sources/bpf-next/arch/x86/include/asm/mwait.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/mwait.h`
- Purpose: exposes MONITOR/MWAIT/MWAITX/TPAUSE primitives and an idle helper.
- Key symbols/config: state masks/macros, `__monitor`, `__monitorx`, `__mwait`, `__mwaitx`, `__sti_mwait`, `mwait_idle_with_hints()`, `__tpause`.
- Dependencies/integration: used by idle loops and low-level power-management code; integrates with speculation buffer clearing, `need_resched()`, polling flags, and CPU bug alternatives.
- Risks: instruction semantics vary by vendor and feature bits; `mwait_idle_with_hints()` relies on exact interrupt/polling ordering to avoid missing wakeups.
- Study notes: the idle helper comment explains the critical `sti; mwait` sequencing and why nothing can be inserted between them.

# Research: sources/bpf-next/arch/x86/include/asm/resctrl.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/resctrl.h`
- x86 resource control/monitoring interface for Intel RDT/resctrl. Defines per-CPU `resctrl_pqr_state`, static keys, task/CPU closid+rmid setters, scheduler fast path `__resctrl_sched_in()`, and encode/decode helpers.
- Depends on jump labels, percpu, scheduler state, and MSR access; integration is scheduler hot path plus resctrl FS enablement. Risks: static-key gating must keep the hot path cheap, MSR writes always update both RMID and CLOSID, and callers must respect preemption-disabled requirements.

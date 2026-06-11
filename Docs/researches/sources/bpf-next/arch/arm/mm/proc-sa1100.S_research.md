# Research: sources/bpf-next/arch/arm/mm/proc-sa1100.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-sa1100.S`
- Purpose: StrongARM-1100/1110 backend with read-buffer controls and suspend support.
- Key symbols/config: `cpu_sa1100_proc_init()` enables userland read-buffer ops, `cpu_sa1100_switch_mm()` invalidates the read buffer via CP15 c9, suspend/resume save domain/PID/control registers.
- Dependencies/integration: Shares most cache/TLB mechanics with SA110 but uses `v4_mc_user_fns` and emits proc-info for both SA1100 and SA1110.
- Risks/study notes: Read-buffer invalidation is the distinguishing hazard; context-switch correctness depends on it. This file is the right place to study if stale read-buffer behavior shows up.

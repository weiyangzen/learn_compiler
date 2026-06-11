# Research: sources/bpf-next/arch/x86/include/asm/kvmclock.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/kvmclock.h`
- Purpose: per-CPU accessor helpers for the Hyper-V/KVM pvclock data structure.
- Key symbols/config: per-CPU pointer `hv_clock_per_cpu`, helpers `this_cpu_pvti()` and `this_cpu_hvclock()`.
- Dependencies/integration: depends on `struct pvclock_vsyscall_time_info`; used by pvclock readers that need fast per-CPU access.
- Risks: assumes the per-CPU pointer is initialized; accessors are intentionally minimal and unchecked.
- Study notes: this is a thin accessor layer, not clock logic.

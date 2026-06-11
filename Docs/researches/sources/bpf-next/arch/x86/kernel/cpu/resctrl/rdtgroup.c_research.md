# Research: sources/bpf-next/arch/x86/kernel/cpu/resctrl/rdtgroup.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/rdtgroup.c`
- Purpose: user-interface-side x86 hooks for resctrl control/monitor configuration.
- Important symbols: static keys `rdt_enable_key`, `rdt_mon_enable_key`, `rdt_alloc_enable_key`; `resctrl_arch_sync_cpu_closid_rmid()`, mon event config read/write helpers, CDP setters/getters, `resctrl_arch_reset_all_ctrls()`.
- Dependencies/integration: updates per-CPU cached `pqr_state`, writes `L2/L3_QOS_CFG` and event-config MSRs, and cooperates with generic resctrl fs code through architecture callbacks.
- Risks/study notes: CDP enable path distinguishes per-domain versus per-CPU hardware programming; all domain walks assume CPU hotplug exclusion (`lockdep_assert_cpus_held()`); reset path rewrites every CLOSID in every control domain.

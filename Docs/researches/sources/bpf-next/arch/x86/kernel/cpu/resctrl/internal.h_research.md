# Research: sources/bpf-next/arch/x86/kernel/cpu/resctrl/internal.h

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/internal.h`
- Purpose: x86-private resctrl definitions shared across the backend.
- Important symbols: `rdt_hw_ctrl_domain`, `rdt_hw_l3_mon_domain`, `rdt_perf_pkg_mon_domain`, `msr_param`, `rdt_hw_resource`, CPUID bitfield unions, `l3_qos_abmc_cfg`.
- Dependencies/integration: bridges generic resctrl structs to x86-specific state via `resctrl_to_arch_*()` helpers; declares AET hooks and provides stubs when `CONFIG_X86_CPU_RESCTRL_INTEL_AET` is off.
- Risks/study notes: several fields are multiplexed between architecture-private state and generic resctrl exposure, so helper usage matters; header also codifies bit meanings for ABMC/SDCIAE and MBM counter-width rules.

# Research: sources/bpf-next/arch/x86/kernel/cpu/resctrl/core.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/core.c`
- Purpose: main x86 resctrl backend: resource definition, capability discovery, domain lifecycle, hotplug handling, vendor-specific MSR programming, and `rdt=` boot-option parsing.
- Important symbols: `domain_list_lock`, per-CPU `pqr_state`, `rdt_alloc_capable`, `rdt_resources_all[]`, `resctrl_arch_online_cpu()` / `offline_cpu()`, `resctrl_cpu_detect()`, `resctrl_arch_late_init()`, `set_rdt_options()`.
- Dependencies/integration: depends on generic resctrl core APIs plus x86 CPUID/MSR helpers; builds control/monitor domains per cache/package scope; late-enables `PERF_PKG` monitoring via Intel AET in `resctrl_arch_pre_mount()`.
- Risks/study notes: concurrency is split across mutex, CPU hotplug locking, and RCU; vendor paths differ materially for CAT/MBA/SMBA; `cache_alloc_hsw_probe()` detects support by writing MSRs, so feature probing is not purely declarative.

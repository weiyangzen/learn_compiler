# Research: sources/bpf-next/arch/powerpc/kernel/sysfs.c

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/sysfs.c`
- Purpose: creates PowerPC CPU sysfs attributes for topology, PMU/SPR controls, DSCR defaults, pseries idle PURR/SPURR, e500 power-management knobs, and CPU hotplug-visible files.
- Important symbols/config: macro-generated `show_*/store_*` SPR helpers, `ppc_enable_pmcs()`, `register_cpu_online()`, `unregister_cpu_online()`, `cpu_add_dev_attr[_group]()`, `topology_init()`, `dev_attr_physical_id`, DSCR handling, and optional `svm` root file. Many paths depend on `CONFIG_PPC64`, `CONFIG_PMU_SYSFS`, `CONFIG_PPC_E500`, `CONFIG_PPC_PSERIES`, `CONFIG_PPC_SVM`.
- Dependencies: per-CPU `struct cpu`, `smp_call_function_single()`, firmware and CPU feature checks, PACA DSCR state, PMU enable callback, cacheinfo hooks, cpuhp state registration.
- Integration role: userspace observability/control surface for many arch CPU features; hotplug online/offline callbacks add/remove per-CPU files dynamically.
- Risks: sysfs stores write SPRs on remote CPUs synchronously, so malformed values can directly perturb hardware state. Attribute exposure is highly feature-conditional; wrong gating could expose unsupported registers.
- Study notes: the macro layer is worth understanding first. DSCR handling is notable because it maintains both a global default and per-CPU PACA defaults, with inheritance interaction for current threads.

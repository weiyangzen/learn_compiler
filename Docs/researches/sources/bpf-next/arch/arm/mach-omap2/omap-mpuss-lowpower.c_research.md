# Research: sources/bpf-next/arch/arm/mach-omap2/omap-mpuss-lowpower.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap-mpuss-lowpower.c`
- Purpose: low-level MPUSS suspend/hotplug machinery for OMAP4/5/DRA7 dual-core systems.
- Important symbols: `struct omap4_cpu_pm_info`, `struct cpu_pm_ops`, `omap4_enter_lowpower()`, `omap4_hotplug_cpu()`, `omap4_mpuss_init()`, `omap4_mpuss_early_init()`, SAR/L2/SCU prep helpers.
- Dependencies: per-CPU powerdomains, SAR RAM layout, secure monitor resume stubs, PRCM/PRM register access, `cpu_suspend()`, cache/L2 save support.
- Integration role: actual CPU/cluster low-power implementation used by cpuidle, suspend, and hotplug; sets wakeup physical addresses and save-state metadata consumed by ROM/low-level resume code.
- Risks: behavior is heavily errata-gated and silicon-specific; early init rewrites CPU1 wake address to avoid kexec/clockdomain races; several paths assume SAR RAM is mapped and valid.
- Study notes: save-state encoding (`0..3`) is a local ABI between this C code and low-level resume code.

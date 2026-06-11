# Research: sources/bpf-next/arch/arm/mach-sunxi/mc_smp.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-sunxi/mc_smp.c`
- Purpose: advanced multi-cluster SMP, hotplug, and power sequencing for sun9i A80 and sun8i A83T using PRCM/CPUCFG/R-CPUCFG blocks plus CCI.
- Important symbols: large register macro set; global MMIO bases; per-SoC node discovery via `sunxi_mc_smp_data[]`; `sunxi_mc_smp_cpu_table` reference-counts CPUs; `sunxi_mc_smp_first_comer` coordinates early CCI enable; `sunxi_mc_smp_init()` installs `sunxi_mc_smp_smp_ops` at `early_initcall`.
- Dependencies/integration: depends on DT `enable-method`, CCI availability, suspend loopback (`cpu_suspend`/`nocache_trampoline`), and assembly entry points from `headsmp.S`.
- Risks/study notes: power sequencing is intricate and SoC-specific, including A83T bit swaps and CPU0 hotplug quirks; shared reference counts plus hotplug race handling are subtle; many failure paths only log and abort initialization, leaving fallback SMP behavior.

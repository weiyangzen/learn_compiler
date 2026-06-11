# Research: sources/bpf-next/arch/arm/mach-sunxi/headsmp.S

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-sunxi/headsmp.S`
- Purpose: low-level trampolines for multi-cluster sunxi secondary boot and resume.
- Important symbols: `sunxi_mc_smp_cluster_cache_enable` conditionally applies Cortex-A15-specific ACTLR/L2ACTLR/L2CTRL tuning, checks `sunxi_mc_smp_first_comer`, and optionally jumps to `cci_enable_port_for_self`; `sunxi_mc_smp_secondary_startup` and `sunxi_mc_smp_resume` chain into generic `secondary_startup`/`cpu_resume`.
- Dependencies/integration: cooperates with `mc_smp.c`, CCI-400 code, and secure counter-offset initialization.
- Risks/study notes: this code runs very early with tight assumptions about CPU type and symbol accessibility; `sunxi_mc_smp_first_comer` must be cache-synchronized correctly from C.

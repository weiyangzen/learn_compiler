# Research: sources/bpf-next/arch/arm/mach-mvebu/kirkwood.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/kirkwood.c`
Purpose: DT machine init for Kirkwood SoCs. Important symbols/config: static platform devices for `kirkwood-cpufreq` and `kirkwood_cpuidle`, `kirkwood_dt_eth_fixup()` to synthesize `local-mac-address` from hardware registers, `kirkwood_disable_mbus_error_propagation()`, `auxdata[]`, and `DT_MACHINE_START(KIRKWOOD_DT, ...)`. Dependencies: DT/OF APIs, clocks, MBUS init, L2 cache init, PM init, restart hook `mvebu_restart`. Integration role: central machine initializer wiring cpufreq/cpuidle/PM, Ethernet DT fixups, and default population. Risks/study notes: several MMIO mappings are minimally checked and not always unmapped; ETH fixup mutates live DT properties and depends on clocks being ungated to avoid CPU hangs.

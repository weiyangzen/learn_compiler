# Research: sources/bpf-next/arch/arm/mach-tegra/sleep.S

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/sleep.S`
- Purpose: shared Tegra assembly helpers for cache disable/flush, MMU shutdown, LP2 finish path, and CPU clock switching.
- Important symbols: `tegra_disable_clean_inv_dcache`, `tegra_init_l2_for_a15`, `tegra_sleep_cpu_finish`, `tegra_shut_off_mmu`, `tegra_switch_cpu_to_pllp`.
- Dependencies/integration: called from both C PM code and SoC-specific suspend/hotplug assembly.
- Risks/study notes: cache/MMU state transitions are central correctness points; `tegra_shut_off_mmu` lives in `.idmap.text` and assumes VA=PA mapping provided by `cpu_suspend`.

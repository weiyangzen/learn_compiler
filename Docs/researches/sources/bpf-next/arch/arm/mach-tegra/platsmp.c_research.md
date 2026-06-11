# Research: sources/bpf-next/arch/arm/mach-tegra/platsmp.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/platsmp.c`
- Purpose: Tegra SMP bring-up across Tegra20, Tegra30, Tegra114, and Tegra124 with chip-ID-specific boot flows.
- Important symbols: `tegra_cpu_init_mask` distinguishes cold vs warm boot CPUs; `tegra20_boot_secondary()`, `tegra30_boot_secondary()`, and `tegra114_boot_secondary()` encode different reset/power/clamp flows; `tegra_smp_prepare_cpus()` enables SCU when present.
- Dependencies/integration: relies on Tegra flow controller, PMC, reset, and clock helpers; exports `tegra_smp_ops` used by `tegra.c`.
- Risks/study notes: warm/cold boot behavior is highly stateful; timeouts or clamp-removal failures return errors but do not attempt recovery.

# Research: sources/bpf-next/drivers/cpuidle/cpuidle-tegra.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-tegra.c`
- Purpose: ARM Tegra cpuidle driver exposing C1, C7, and CC6 states, including coupled cluster power-off handling for platforms where multiple CPUs must coordinate entry.
- Important symbols/config: `enum tegra_state` defines `TEGRA_C1`, `TEGRA_C7`, `TEGRA_CC6`; `tegra_idle_barrier`/`tegra_abort_flag` coordinate coupled entry aborts; `tegra_idle_driver` declares the state table and marks CC6 with `CPUIDLE_FLAG_COUPLED`.
- Dependencies: Tegra flow controller, PMC, suspend paths, Trusted Foundations firmware hook, ARM cpuidle helpers, coupled-idle core support, `CONFIG_PM_SLEEP` for deeper states.
- Integration role: probe tailors the shared driver to chip ID and suspend-mode readiness, disabling unsupported states for Tegra20/114/124 and then registering one driver over `cpu_possible_mask`.
- Risks/study notes: CC6 entry depends on secondaries parking and GIC/cluster shutdown ordering; `tegra_cpuidle_coupled_barrier()` explicitly aborts on pending SGIs because GIC pending SGI state is not preserved; C7 selection is remapped on Tegra30 CPU0 because CPU0 power-gating semantics affect the whole cluster.

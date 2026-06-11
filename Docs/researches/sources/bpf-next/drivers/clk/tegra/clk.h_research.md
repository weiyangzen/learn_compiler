# Research: sources/bpf-next/drivers/clk/tegra/clk.h

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk.h`
- Internal Tegra clock-framework header: defines CAR register offsets, reset/enable banks, valid enable masks for Tegra210, and the core data structures for sync sources, fractional dividers, PLLs, peripheral gates, super muxes, SDMMC muxes, init tables, and DT/dev lookup plumbing.
- Important symbols are the flag sets (`TEGRA_DIVIDER_*`, `TEGRA_PLL_*`, `TEGRA_PERIPH_*`, `TEGRA20/210_*`), constructor macros such as `TEGRA_CLK_PERIPH` / `TEGRA_INIT_DATA*`, and the many `tegra_clk_register_*()` prototypes that form the internal registration ABI between SoC-specific clock init code and generic Tegra clock implementations.
- Integration is entirely with the common clock framework, DT/provider registration, PMC/CAR MMIO access, and optional EMC support under `CONFIG_TEGRA124_CLK_EMC`; main risk is misuse of register/flag contracts causing invalid writes or bad rate programming, especially because the header exposes raw offsets, magic validation values, and callback-heavy PLL parameter contracts.

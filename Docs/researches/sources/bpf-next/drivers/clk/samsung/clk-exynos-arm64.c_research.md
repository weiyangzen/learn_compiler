# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos-arm64.c

Source group: `group-001171-1d66f7c1f4eb`
Grouped report: `Docs/researches/groups/group-001171-1d66f7c1f4eb_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos-arm64.c`
- Purpose: shared arm64 Exynos CMU registration and PM support. It centralizes early CMU initialization, parent-clock enabling, runtime-PM-aware registration, and suspend/resume save-restore handling.
- Important helpers: `is_gate_reg()`, `is_pll_conx_reg()`, and `is_pll_con1_reg()` classify register offsets heuristically. `exynos_arm64_init_clocks()` iterates `cmu->clk_regs` and either forces manual PLL mode (`PLL_CON1_MANUAL`) or manual gate mode (`GATE_MANUAL`, clearing `GATE_ENABLE_HWACG`), optionally enabling global auto-gating through `cmu->option_offset`.
- Registration paths: `exynos_arm64_register_cmu()` is the lightweight init-time path that enables the CMU bus clock, initializes registers, then calls `samsung_cmu_register_one()`. `exynos_arm64_register_cmu_pm()` is the full platform-driver path that prepares PM state, maps the resource, creates a `samsung_clk_provider`, enables runtime PM, registers clocks/provider, and enables dynamic root clock gating support.
- PM model: `struct exynos_arm64_cmu_data` caches CMU register dumps, optional sysreg dumps, suspend-only register lists, bus clock handles, and provider context. Suspend saves register state, temporarily enables parent clocks, writes suspend overrides, and disables the main CMU clock; resume re-enables clocks and restores CMU/sysreg state.
- Dependencies/integration: consumes `struct samsung_cmu_info` fields populated by SoC clock drivers, uses DT clock-parent counts, and relies on Samsung helper APIs such as `samsung_clk_init()`, `samsung_cmu_register_clocks()`, `samsung_clk_save()/restore()`, and `samsung_en_dyn_root_clk_gating()`.
- Risks: `exynos_arm64_init_clocks()` calls `panic()` if `of_iomap()` fails, so mapping failure is fatal during init. The register-classification logic is range-based, meaning unusual register layouts must still fit these assumptions or manual/auto mode programming may hit unintended registers.
- Study notes: this file explains why SoC-specific drivers can stay almost entirely declarative. Most ARTPEC/Exynos arm64 CMU drivers just fill `samsung_cmu_info` and hand it here.

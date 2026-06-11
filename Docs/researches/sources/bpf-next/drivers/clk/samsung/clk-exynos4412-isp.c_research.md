# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos4412-isp.c

Source group: `group-001173-67bc924955f3`
Grouped report: `Docs/researches/groups/group-001173-67bc924955f3_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos4412-isp.c`
Purpose: runtime PM-aware clock driver for the Exynos4412 ISP power-domain CMU, separated from the main Exynos4 clock file because the ISP registers live in a power-gated block.

Important symbols/configuration:
- ISP-local registers: `E4X12_DIV_ISP0`, `E4X12_DIV_ISP1`, `E4X12_GATE_ISP0`, `E4X12_GATE_ISP1`.
- `CLKS_NR_ISP` sizes the clock provider to ISP-specific IDs.
- `exynos4x12_isp_div_clks` defines ISP and MCUISP dividers.
- `exynos4x12_isp_gate_clks` exposes functional and SMMU gates for ISP subblocks.
- `exynos4x12_clk_isp_save` plus `exynos4x12_save_isp` support suspend/resume register preservation.

Dependencies:
- Uses Samsung clock core helpers from `clk.h`.
- Uses platform driver, OF matching, and runtime PM APIs.
- Clock IDs come from `dt-bindings/clock/exynos4.h`.

Integration role:
- `exynos4x12_isp_clk_probe()` ioremaps the ISP resource, allocates save-state storage, creates a local `samsung_clk_provider`, enables runtime PM long enough to touch registers, registers ISP dividers/gates, and adds the OF provider.
- `exynos4x12_isp_pm_ops` routes runtime suspend/resume through explicit save/restore and late system sleep through `pm_runtime_force_*`.
- `core_initcall` registers the platform driver after the main clock framework is available.

Risks:
- Probe does `pm_runtime_get_sync(dev)` but does not inspect its return value.
- Save-state storage is global (`exynos4x12_save_isp`), so the design assumes a single instance.
- Parent clock names such as `"aclk200"` and `"aclk400_mcuisp"` must already exist from the main Exynos4 provider.

Study notes:
- This file is a good example of domain-local CMU registration layered on top of a global clock tree.
- The separation between bus/functional gates and serial/I2C/PWM/WDT gates mirrors the ISP firmware/control CPU split.

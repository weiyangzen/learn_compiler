# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos5420.c

Source group: `group-001173-67bc924955f3`
Grouped report: `Docs/researches/groups/group-001173-67bc924955f3_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos5420.c`
Purpose: main clock driver for Exynos5420 and Exynos5800, including top-level PLLs, large shared mux/div/gate tables, CPU/KFC clocks, suspend handling, and multiple power-domain sub-CMUs.

Important symbols/configuration:
- `enum exynos5x_soc` selects 5420 vs 5800 data overlays.
- `exynos5x_clk_regs`, `exynos5800_clk_regs`, and `exynos5420_set_clksrc` define suspend save/forced-mask behavior.
- Shared clock topology lives in `exynos5x_mux_clks`, `exynos5x_div_clks`, `exynos5x_gate_clks`; SoC-specific additions are layered via `exynos5420_*` and `exynos5800_*`.
- `exynos5x_plls` covers 11 PLLs; rate tables are attached conditionally for 24 MHz input, with a special `exynos5422_bpll_rate_table` used on the 5800 path.
- `exynos5x_*_subcmu` descriptors split DISP/GSC/G3D/MFC/MSCL and MAU domain clocks into power-domain-managed providers.
- `exynos5420_cpu_clks` / `exynos5800_cpu_clks` define EGL and KFC cluster frequency transition tables.

Dependencies:
- Uses `clk.h`, `clk-cpu.h`, and `clk-exynos5-subcmu.h`.
- Consumes clock IDs from `dt-bindings/clock/exynos5420.h`.
- Uses OF mapping, fixed external clock registration, and Samsung suspend helpers.

Integration role:
- `exynos5x_clk_init()` maps the CMU, registers external/fixed/fixed-factor/PLL clocks, adds shared and SoC-specific mux/div/gate tables, registers CPU clocks, installs extended sleep handling, initializes the appropriate sub-CMU list, force-enables key top-path clocks, and exports the provider.
- `CLK_OF_DECLARE_DRIVER` binds separate compatibles for `exynos5420` and `exynos5800`.
- `clk_prepare_enable()` is used to keep `CLK_MOUT_SW_ACLK_G3D` and `CLK_MOUT_BPLL` always on for bus and DRAM stability.

Risks:
- The topology is very large and highly string-coupled; ordering and spelling errors have broad blast radius.
- Suspend support mixes generic register save with forced source masks and domain-specific sub-CMU save rules; omissions would be subtle.
- Permanent enables for G3D-top and BPLL are intentional but make power/debug behavior less obvious.
- 5800-specific clock paths rely on many extra fixed-factor and mux aliases (`ff_dout_spll2`, `mout_user_*`) that must stay internally consistent.

Study notes:
- Start with `exynos5x_clk_init()` to understand the registration sequence, then inspect `exynos5x_subcmus`/`exynos5800_subcmus`.
- The file demonstrates three layers of composition: shared base data, SoC-specific overlays, and power-domain sub-CMUs.
- CPU clocks here are cluster-specific (`armclk`, `kfcclk`) and distinct from ordinary domain clocks.

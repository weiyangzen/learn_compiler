# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos5260.c

Source group: `group-001173-67bc924955f3`
Grouped report: `Docs/researches/groups/group-001173-67bc924955f3_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos5260.c`
Purpose: multi-CMU clock description for Exynos5260. One source file defines many separate CMU providers (`AUD`, `DISP`, `EGL`, `FSYS`, `G2D`, `G3D`, `GSCL`, `ISP`, `KFC`, `MFC`, `MIF`, `PERI`, `TOP`) and registers each through `CLK_OF_DECLARE`.

Important symbols/configuration:
- `CLKS_NR_*` constants size each domain’s local clock ID space from DT bindings.
- Shared PLL tables: `pll2550_24mhz_tbl` for most PLLs, `pll2650_24mhz_tbl` for `AUD_PLL`.
- Each CMU block follows the same pattern: `*_clk_regs`, `PNAME(...)`, mux/div/gate/pll arrays, `struct samsung_cmu_info`, init function.
- `top_cmu` is the hub: it defines fixed-rate PHY clocks, top PLLs, cross-domain muxes/dividers, and feeds many downstream domain-local names.
- Domain CMUs such as `aud_cmu`, `disp_cmu`, `gscl_cmu`, `isp_cmu`, `peri_cmu` mostly consume names produced by `top_cmu`.

Dependencies:
- Uses register definitions from `clk-exynos5260.h`, Samsung helpers from `clk.h`, and PLL helpers from `clk-pll.h`.
- Consumes clock IDs from `dt-bindings/clock/exynos5260-clk.h`.

Integration role:
- Every `CLK_OF_DECLARE` creates an independent OF clock provider for one CMU node.
- Top-level outputs like `dout_aclk_*`, `mout_*`, and fixed PHY clocks are intended to be referenced by child CMUs through string parent names.
- CPU-like clusters (`EGL`, `KFC`) are modeled as CMUs with PLLs and dividers but no `clk-cpu.h` transition tables in this visible subset.

Risks:
- This file is extremely string-name dependent; cross-CMU parent typos are hard to catch at compile time.
- Registration success depends on DT instantiating CMU nodes in a workable order.
- A few parent assignments are visually surprising, e.g. `PERI_SCLK_SPDIF` is gated from `"dout_sclk_peri_spi0_b"` rather than a SPDIF-named path, which is worth validating.
- The monolithic file makes review harder because inter-domain dependencies are spread across hundreds of symbols.

Study notes:
- Read `top_cmu` first; most other CMUs consume clocks it creates.
- The repeated `samsung_cmu_register_one(np, &...);` pattern makes this a catalog of declarative clock domains rather than a single procedural driver.
- `*_clk_regs` arrays are important for suspend/debug coverage; they show which registers each domain considers stateful.

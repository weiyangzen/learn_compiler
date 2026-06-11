# Research: sources/bpf-next/drivers/clk/samsung/clk-exynosautov920.c

Source group: `group-001178-79976169f591`
Grouped report: `Docs/researches/groups/group-001178-79976169f591_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynosautov920.c`
- Purpose: Common Clock Framework driver for ExynosAuto v920. It models multiple clock management units (CMU_TOP, CPUCL0/1/2, PERIC0/1, MISC, HSI0/1/2, M2M, MFC, MFD, G3D) as static clock topology data and registers them from DT.
- Important symbols: `CLKS_NR_*` size each domain’s clock ID space against `dt-bindings/clock/samsung,exynosautov920.h`; `top_*_clks` define the root PLL/mux/div/fixed-factor tree; `cpu_pll_rates` is reused by all CPU cluster PLLs; each domain is wrapped in a `struct samsung_cmu_info`.
- Dependencies: Linux CCF/OF/platform headers, Samsung clock helper macros from `clk.h` and `clk-exynos-arm64.h`, and DT clock IDs. The code is mostly declarative: `PLL`, `MUX`, `DIV`, `FFACTOR`, `PNAME`, `CLK_OF_DECLARE`.
- Integration role: `CMU_TOP` is the root provider for most named parents (`dout_shared*`, `dout_clkcmu_*`). `CPUCL0/1/2` are also registered early with `CLK_OF_DECLARE` because CPU clocks must exist before normal platform probing. Later/peripheral domains are matched by `exynosautov920_cmu_of_match` and registered via `exynos_arm64_register_cmu()` in `exynosautov920_cmu_probe()`.
- Clock topology notes: the top domain builds a reusable shared-PLL fabric (`fout_shared[0-5]_pll`, `dout_shared*_div[1-4]`) and exports many cross-domain `dout_clkcmu_*` clocks. Smaller domains mostly add “*_USER” muxes plus local dividers; `HSI2` and `G3D` additionally have local PLLs, and `MISC` contributes fixed factors like `dout_misc_otp` and `dout_misc_osc_div2`.
- Risks: this file is highly table-driven, so correctness depends on register offsets, mux widths, and parent ordering being exact. The explicit “last ID + 1” comments on `CLKS_NR_*` highlight ABI sensitivity with DT bindings. There is also a visible duplicated offset definition for `PLL_LOCKTIME_PLL_SHARED4` and `PLL_LOCKTIME_PLL_SHARED5` (`0x0018`), which is worth verifying against hardware docs.
- Study notes: read each domain as `PNAME` parents -> `MUX` selection -> `DIV` shaping -> `samsung_cmu_info` export. Cross-domain names like `dout_clkcmu_*` are the main integration seam. No tests or runtime validation are present here; failures would likely appear as missing/unusable clocks at boot.

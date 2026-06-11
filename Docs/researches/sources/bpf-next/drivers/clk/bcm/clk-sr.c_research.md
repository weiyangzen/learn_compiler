# Research: sources/bpf-next/drivers/clk/bcm/clk-sr.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-sr.c`
- Purpose: Stingray/SR SoC-specific iProc PLL descriptions, mixing `CLK_OF_DECLARE` and platform-driver based registration.
- Important symbols/configuration: many `iproc_pll_ctrl`/`iproc_clk_ctrl` tables (`sr_genpll0/2/3/4/5`, `sr_lcpll0/1/pcie`), use of `IPROC_CLK_PLL_NEEDS_SW_CFG`, optional fractional NDIV, and `sr_clk_dt_ids`/`sr_clk_probe()`.
- Dependencies: `clk-iproc.h`, DT bindings from `<dt-bindings/clock/bcm-sr.h>`, generic iProc engine, platform driver core.
- Integration role: supplies hardware register maps to `iproc_pll_clk_setup()`. `sr_genpll3` is declared directly from OF; the rest are matched through a builtin platform driver.
- Risks: mixed registration styles imply DT integration differences across compatible strings; some channel descriptors omit `IPROC_CLK_AON`, so runtime disable is allowed and must match real hardware expectations.
- Study notes: useful for seeing the same generic iProc backend used through both early OF declarations and later platform probing.

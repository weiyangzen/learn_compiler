# Research: sources/bpf-next/drivers/clk/imx/clk-pll14xx.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-pll14xx.c`
- Purpose: shared driver for i.MX14xx-style PLLs, covering integer 1416x and fractional 1443x variants.
- Important symbols: register masks (`GNRL_CTL`, `DIV_CTL0/1`, `LOCK_STATUS`, etc.), rate tables `imx_pll1416x_tbl`/`imx_pll1443x_tbl`, helpers `imx_pll14xx_calc_settings()`, `clk_pll1416x_set_rate()`, `clk_pll1443x_set_rate()`.
- Dependencies: `clk.h`, bitfield helpers, polling for lock, exported config structs `imx_1443x_pll`, `imx_1443x_dram_pll`, `imx_1416x_pll`.
- Integration role: generic PLL constructor `imx_dev_clk_hw_pll14xx()` used by SoC clock drivers to instantiate programmable PLLs with optional static rate tables and special flags.
- Risks/study notes: rate calculation mixes table lookups, glitch-free `kdiv` updates, and brute-force search; bypass/reset sequencing is hardware-specific and timing-sensitive; unsupported requested rates on 1416x are rejected rather than approximated.

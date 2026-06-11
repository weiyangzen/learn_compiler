# Research: sources/bpf-next/drivers/clk/imx/clk-imx8mp.c

Source group: `group-001104-c9ade6c2753b`
Grouped report: `Docs/researches/groups/group-001104-c9ade6c2753b_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx8mp.c`
- Purpose: full i.MX8M Plus top-level clock driver, including PLL programming, CCM composites, CCGR gates, and SoC-specific max-rate constraints.
- Important symbols/config: hundreds of `imx8mp_*_sels[]` tables encode mux parents; `share_count_nand/media/usb/audio` manage shared gate bits; `struct imx8mp_clock_constraints` plus `imx8mp_clock_*_constraints[]` define datasheet-derived rate ceilings; `imx8mp_clocks_apply_constraints()` enforces them with `clk_hw_set_rate_range()`.
- Dependencies: `dt-bindings/clock/imx8mp-clock.h`, `linux/units.h` for `HZ_PER_MHZ`, ANATOP and CCM DT mappings, `clk.h` helpers, and optional DT property `fsl,operating-mode` for `"nominal"` vs `"overdrive"` limits.
- Integration role: registers PLLs/ref muxes/bypass/out gates, fixed SYS PLL derived clocks, core/bus/media/audio/peripheral composites, shared CCGR roots, CPU clock `IMX8MP_CLK_ARM`, then applies common constraints and optional mode-specific constraints before publishing the onecell provider and UART aliases.
- Risks and study notes: this file mixes topology definition with policy enforcement, so mistakes in either the parent tables or constraint tables can be hard to spot; max-rate ranges only help if consumers use the common-clock API; several comments note datasheet typos and manual corrections; unlike 8MM/8MN, SYS_PLL1 and SYS_PLL2 are modelled as programmable PLLs rather than fixed-frequency stand-ins.

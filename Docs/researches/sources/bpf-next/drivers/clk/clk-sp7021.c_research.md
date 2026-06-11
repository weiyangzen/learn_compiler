# Research: sources/bpf-next/drivers/clk/clk-sp7021.c

Source group: `group-001098-1da219323ddf`
Grouped report: `Docs/researches/groups/group-001098-1da219323ddf_research.md`

## `sources/bpf-next/drivers/clk/clk-sp7021.c`
- Purpose: platform clock controller driver for Sunplus SP7021, covering several PLL types plus a large table of gate clocks.
- Important symbols/config:
  - `struct sp_pll` abstracts PLL registers, bypass/power bits, divider field geometry, and special parameter storage for PLLTV/PLLA.
  - `DIV_TV` and `DIV_A` switch the rate logic into two special PLL implementations: `plltv_*` and `plla_*`.
  - `sp_clk_gates[]` encodes gate register/bit positions and whether a gate uses the external clock or system PLL as parent.
- Dependencies: MMIO (`readl`/`writel`), CCF, OF platform driver, `dt-bindings/clock/sunplus,sp7021-clkc.h`, `linux/hw_bitfield.h`.
- Integration role:
  - Maps three MMIO resources (clock, PLL, system).
  - Registers base PLLs (`plla`, `plle`, `pllf`, `plltv`, `pllsys`) plus derived fixed-rate outputs and then all gate clocks via a onecell provider.
- Risks:
  - `plla` is table-driven and only supports three hard-coded output rates from vendor data.
  - `plltv_fractional_div()` is search-based and optimized for closeness, not exact proof of optimality.
  - Global gate indexing depends entirely on external `CLK_*` numbering matching the registration order; the file itself provides little local guardrail.
- Study notes: this driver is useful for seeing three styles in one file: generic integer PLLs, a vendor-specific fractional PLL search, and mass gate registration.

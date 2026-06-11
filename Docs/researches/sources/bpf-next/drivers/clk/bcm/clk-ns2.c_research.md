# Research: sources/bpf-next/drivers/clk/bcm/clk-ns2.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-ns2.c`
- Purpose: Northstar2 SoC-specific iProc PLL clock descriptions and DT hookup.
- Important symbols/configuration: static `iproc_pll_ctrl` descriptors (`genpll_scr`, `genpll_sw`, `lcpll_ddr`, `lcpll_ports`), per-channel `iproc_clk_ctrl` arrays, and `CLK_OF_DECLARE()` init hooks. Local macros (`REG_VAL`, `AON_VAL`, `RESET_VAL`, `DF_VAL`, `VCO_CTRL_VAL`, `ENABLE_VAL`) make descriptor tables readable.
- Dependencies: `clk-iproc.h`, DT clock binding IDs from `<dt-bindings/clock/bcm-ns2.h>`, generic implementation in `clk-iproc-pll.c`.
- Integration role: pure metadata layer; each compatible string maps a DT node to `iproc_pll_clk_setup()` with the appropriate register layout.
- Risks: comments note undefined `bypass_shift` on NS2 and force it to `0`; this is safe only because the generic code never uses it here. No VCO lookup tables are supplied, so runtime rate support is limited to what generic calc logic/flags allow.
- Study notes: use this as an example of how the iProc framework is specialized entirely through tables, with almost no executable logic.

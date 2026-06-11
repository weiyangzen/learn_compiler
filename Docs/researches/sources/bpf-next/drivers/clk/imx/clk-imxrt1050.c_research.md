# Research: sources/bpf-next/drivers/clk/imx/clk-imxrt1050.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imxrt1050.c`
- Purpose: i.MXRT1050 CCM/anatop clock driver wiring core PLLs, PFDs, muxes, dividers, and a small set of gated peripheral clocks.
- Important symbols: selector tables (`pll_ref_sels`, `pre_periph_sels`, `lcdif_sels`, etc.) and single probe `imxrt1050_clocks_probe()`.
- Dependencies: `imxrt1050-clock.h`, local `clk.h` helpers for PLLv3/PFD/gates, anatop DT node `"fsl,imxrt-anatop"`, CCF onecell provider.
- Integration role: registers oscillator input, PLL1/2/3/5, PFD outputs, key bus clocks (`arm_podf`, `ahb`, `ipg`, `per`), then selected consumer gates like USDHC, LPUART1, LCDIF, DMA.
- Risks/study notes: visibly incomplete placeholder parent `"todo"` in `periph_sels[]`; small device subset only, so this is not a full chip clock inventory; correctness is highly tied to hardcoded bitfields and register offsets.

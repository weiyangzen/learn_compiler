# Research: sources/bpf-next/drivers/clk/nxp/clk-lpc32xx.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/nxp/clk-lpc32xx.c`
- Purpose: comprehensive LPC32xx clock driver covering SCB clocks, PLLs, muxes, dividers, composite UART/PWM/SD/LCD clocks, DDRAM policy, and USB-controller-local clocks.
- Important symbols: large clock ID enum split between public/internal/subclock IDs, `clk_proto[]` declarative topology, multiple custom clock structs/ops (`lpc32xx_clk`, `lpc32xx_pll_clk`, `lpc32xx_usb_clk`, etc.), `clk_hw_proto[]`, `lpc32xx_clk_register()`, `lpc32xx_clk_init()`, `lpc32xx_usb_clk_init()`.
- Dependencies: SCB regmap, separate USB MMIO region, dt-binding indices from `lpc32xx-clock.h`, generic CCF plus many custom ops for PLL and mask-based clocks.
- Integration role: builds almost the entire SoC clock tree declaratively from metadata tables, publishes one provider for SCB clocks and another for USB-local clocks, and applies boot quirks/defaults (USB PLL to 48 MHz, force ARM/HCLK/VFP on, disable NAND clocks).
- Risks: complexity is high; many clocks are composites of custom sub-HWs, so parent/child ordering matters. `clk_hclk_pll_determine_rate()` and USB PLL search encode strict hardware constraints manually; mistakes there affect system-critical clocks. `lpc32xx_clk_div_quirk()` patches register state at boot to avoid zero/divider ambiguity, indicating hardware encoding hazards.
- Study notes: the file is a mini framework. Public clock topology lives in `clk_proto[]`, while `clk_hw_proto[]` supplies implementation objects and register semantics.

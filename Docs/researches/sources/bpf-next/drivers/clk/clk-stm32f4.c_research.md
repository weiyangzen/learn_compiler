# Research: sources/bpf-next/drivers/clk/clk-stm32f4.c

Source group: `group-001098-1da219323ddf`
Grouped report: `Docs/researches/groups/group-001098-1da219323ddf_research.md`

## `sources/bpf-next/drivers/clk/clk-stm32f4.c`
- Purpose: early-init RCC clock tree driver for STM32F4/F7 families, covering system clocks, PLLs, bus dividers, peripheral gates, RTC/LSE/LSI handling, and many SoC-specific auxiliary muxes.
- Important symbols/config:
  - Large static tables (`stm32f429_gates`, `stm32f469_gates`, `stm32f746_gates`, `stm32f769_gates`) encode gate name/parent/register-bit topology per chip family.
  - `struct stm32f4_pll`, `stm32f4_pll_div`, and `stm32f4_pll_ssc` model PLL VCOs, post-dividers, and spread-spectrum configuration.
  - `stm32f4_rcc_init()` is the core constructor invoked by `CLK_OF_DECLARE_DRIVER`; it builds the entire tree from MMIO registers and DT parent names.
  - Optional SSCG DT properties: `st,ssc-modfreq-hz`, `st,ssc-moddepth-permyriad`, `st,ssc-modmethod`.
- Dependencies: early OF clock init, MMIO, regmap/syscon for backup-domain write protection, CCF gate/mux/divider/composite helpers, STM32 dt-bindings.
- Integration role:
  - Provides indexed clock lookup that translates DT primary/secondary IDs into entries in a global `clks[]` array via gate maps.
  - Models both primary system sources (`hsi`, `hse`, PLLs, APB/AHB trees) and many secondary/audio/display/UART/I2C domain clocks.
- Risks:
  - Uses global static state (`base`, `clks`, `pdrm`, gate maps), so the code is architected as a singleton early-init driver.
  - Error handling after partial registration is coarse; failures often just free the top-level array and unmap registers without unregistering already-created clocks.
  - Backup-domain modification helpers are embedded in clock ops, so RTC/LSE-related clock changes have side effects beyond plain mux/gate control.
- Study notes: this is a large reference implementation for SoC-wide RCC modeling; the most useful reading path is `stm32f4_rcc_init()`, then PLL registration, then aux clock tables.

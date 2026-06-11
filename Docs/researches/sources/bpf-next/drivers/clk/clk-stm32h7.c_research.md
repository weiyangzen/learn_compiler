# Research: sources/bpf-next/drivers/clk/clk-stm32h7.c

Source group: `group-001098-1da219323ddf`
Grouped report: `Docs/researches/groups/group-001098-1da219323ddf_research.md`

## `sources/bpf-next/drivers/clk/clk-stm32h7.c`
- Purpose: early-init RCC clock tree driver for STM32H7, modeling oscillators, system muxes, bus clocks, three PLL VCOs with output dividers, kernel clocks, RTC, and MCO outputs.
- Important symbols/config:
  - `struct composite_clk_cfg` plus `get_cfg_composite_div()` drive table-based creation of composite mux/div/gate clocks.
  - `struct stm32_pll_obj` combines a ready-gated PLL enable with an internal fractional-divider rate calculator.
  - Key static tables: `stm32_mclk`, `stm32_oclk`, `stm32_pll`, `stm32_odf`, `pclk`, and `kclk`.
- Dependencies: early OF init, MMIO, syscon/regmap for backup-domain write access, CCF composite helpers, STM32H7 dt-bindings.
- Integration role:
  - `stm32h7_rcc_init()` maps RCC, wires external DT parent names (`hse`, `lse`, `i2s`), registers fixed internal oscillators, then constructs the clock hierarchy into a `clk_hw_onecell_data`.
  - Exposes both high-level system clocks and a large set of peripheral/kernel clocks with dedicated muxes.
- Risks:
  - The expression `hws[CSI_KER_DIV122 + n] = ...` uses loop variable `n` after the oscillator-registration loop, which makes the index depend on the previous loop length and looks fragile/possibly wrong.
  - The VCO clocks returned by `clk_register_stm32_pll()` are registered but not stored in `hws[]`; only the named ODF outputs are indexed for later lookup.
  - Like the STM32F4 driver, this is global singleton-style code with little teardown logic.
- Study notes: read this as a table-driven composite-clock generator. The most important control flow is `stm32h7_rcc_init()` plus the PLL/OFD special ops that temporarily disable PLLs before divider updates.

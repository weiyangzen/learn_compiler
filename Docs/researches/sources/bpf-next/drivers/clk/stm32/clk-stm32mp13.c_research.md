# Research: sources/bpf-next/drivers/clk/stm32/clk-stm32mp13.c

Source group: `group-001185-63425b557d1d`
Grouped report: `Docs/researches/groups/group-001185-63425b557d1d_research.md`

## `sources/bpf-next/drivers/clk/stm32/clk-stm32mp13.c`
- Purpose: STM32MP13 RCC driver built on the generic `clk-stm32-core` layer; it contributes static metadata tables and predeclared clock objects for this SoC.
- Important symbols/configuration:
  - Enumerations `enum_gate_cfg`, `enum_div_cfg`, `enum_mux_cfg`, and `security_clk` define indices into shared tables.
  - Static config tables:
    - `stm32mp13_gates[]` describe offsets/bit positions, with many set/clear gates via `RCC_CLR_OFFSET`.
    - `stm32mp13_dividers[]` and `stm32mp13_muxes[]` describe register fields; some muxes are flagged `MUX_SAFE`.
    - `stm32mp13_security[]` maps `sec_id` values to RCC security status bits.
  - Many `static struct clk_stm32_gate` and `static struct clk_stm32_composite` objects use `CLK_HW_INIT*` macros; the actual binding to MMIO happens later in core registration.
  - `stm32mp13_clock_cfg[]` is the declarative manifest mapping DT binding IDs to those objects via `STM32_*_CFG`.
  - `stm32mp13_clock_is_provided_by_secure()` reads RCC security bits to skip clocks owned by secure world.
  - Shared-mux handling:
    - `struct multi_mux` table `stm32_mp13_multi_mux[]`
    - `stm32mp13_is_multi_mux()` returns the sibling clock sharing the same hardware mux.
- Dependencies: generic core/reset code, DT binding `stm32mp13-clks.h`, RCC register definitions from `stm32mp13_rcc.h`, platform device ioremap.
- Integration role: supplies `stm32_rcc_init()` with `stm32mp13_data`, including clock tables, gate counters, reset description, and security callback.
- Risks:
  - `STM32MP1_RESET_ID_MASK`/`STM32MP1_LAST_CLK` names are reused in MP13, which is harmless but confusing.
  - `tzpc` clock object uses `GATE_TZC`; naming vs gate index looks inconsistent and needs care during review.
  - Shared muxes rely on `is_multi_mux()` for logical reparenting; if a shared mux is omitted from `stm32_mp13_multi_mux[]`, sibling clocks can become logically stale.
  - Safe mux behavior assumes index 0 is safe for FMC/QSPI/SDMMC.
- Study notes: MP13 is the cleanest example of the generic framework in use: static gate/mux/div tables + static clock objects + one `clock_config` array.

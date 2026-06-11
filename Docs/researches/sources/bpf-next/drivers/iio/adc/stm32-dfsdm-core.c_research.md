# Research: sources/bpf-next/drivers/iio/adc/stm32-dfsdm-core.c

Source group: `group-001936-4fbe2c521ed6`
Grouped report: `Docs/researches/groups/group-001936-4fbe2c521ed6_research.md`

## `sources/bpf-next/drivers/iio/adc/stm32-dfsdm-core.c`
- Purpose: shared DFSDM core driver for the STM32 peripheral block. It owns MMIO/regmap setup, clocks/runtime PM, hardware identification, resource sizing, and child-device population.
- Important symbols/configuration: `dfsdm_priv` wraps exported `struct stm32_dfsdm`; `stm32_dfsdm_start_dfsdm()/stop_dfsdm()` refcount global enable and SPI clock-out programming; `stm32_dfsdm_parse_of()` handles base address, clocks, and `spi-max-frequency`; `stm32_dfsdm_probe_identification()` reads `IPIDR/HWCFGR/VERR` when available.
- Dependencies: platform bus, clocks, runtime PM, pinctrl sleep/default states, regmap MMIO backend, OF child population, shared register macros from `stm32-dfsdm.h`.
- Integration role: parent MFD-like driver matched by `st,stm32h7-dfsdm` or `st,stm32mp1-dfsdm`; allocates filter/channel arrays and spawns child ADC/audio devices via `of_platform_populate()`.
- Risks: `n_active_ch` refcount correctness is critical because it gates global power and `CKOUT`; runtime/system suspend logic must stay balanced with `devm_regmap_init_mmio_clk()` and explicit clock prepare/unprepare; child counting vs. hardware-reported filter count is validated only on IPs with identification registers.
- Study notes: this file is mostly lifecycle glue. Read probe/remove and PM callbacks first, then the exported start/stop helpers because the ADC driver relies on them for every conversion path.

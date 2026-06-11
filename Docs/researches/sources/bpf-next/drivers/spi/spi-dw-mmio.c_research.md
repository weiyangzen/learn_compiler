# Research: sources/bpf-next/drivers/spi/spi-dw-mmio.c

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-dw-mmio.c`
- Purpose: platform/MMIO wrapper around the DW SPI core, responsible for resource mapping, clocks/resets, runtime PM, and SoC-specific quirks or chip-select handling.
- Important symbols: `struct dw_spi_mmio` embeds `struct dw_spi`; `dw_spi_mmio_probe()` wires registers/IRQ/clocks/reset and calls `dw_spi_add_controller()`; vendor init hooks like `dw_spi_mscc_*_init()`, `dw_spi_elba_init()`, `dw_spi_pssi_init()`, `dw_spi_hssi_init()` customize `dws`.
- Dependencies: platform bus, clk/reset/regmap/syscon APIs, OF/ACPI match data, DW DMA setup helpers from `spi-dw.h`.
- Integration role: translates firmware match data into per-SoC initialization, then exposes a standard DW controller instance to the shared core.
- Risks: several SoCs override CS because native DW CS deasserts when TX FIFO empties; incorrect override timing breaks flash-style transfers. Quirked `fifo_len = 31` on Mount Evans IMC and Canaan K210 avoids documented FIFO corruption/overrun behavior.
- Study notes: this file is mostly glue; the most meaningful logic is the per-platform `set_cs` implementations and the probe/suspend/resume flow around `reset_control_*`, clocks, and `dw_spi_suspend_controller()` / `dw_spi_resume_controller()`.

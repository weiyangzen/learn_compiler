# Research: sources/bpf-next/drivers/spi/atmel-quadspi.c

Source group: `group-003299-09f5f6559989`
Grouped report: `Docs/researches/groups/group-003299-09f5f6559989_research.md`

## `sources/bpf-next/drivers/spi/atmel-quadspi.c`
- Purpose: spi-mem controller driver for Atmel/Microchip QSPI/OSPI hardware across several SoCs, including older QSPI blocks and newer SAMA7/SAM9 octal-capable controllers.
- Important symbols: `struct atmel_qspi` stores MMIO bases, clocks, DMA channels, cached mode registers, and capability/ops pointers; `struct atmel_qspi_caps` captures per-SoC feature flags; `struct atmel_qspi_ops` abstracts old vs SAMA7G5-style setup/transfer paths.
- Core logic: `supports_op()` validates bus width/address/dummy patterns against mode tables; `set_cfg()` / `sama7g5_set_cfg()` program `IAR/ICR/IFR`; `transfer()` performs AHB-window I/O or DMA; `exec_op()` wraps runtime PM and bounds-checks against `mmap_size`.
- Dependencies: spi-mem core, platform resources named `qspi_base` and `qspi_mmap`, clocks (`pclk`, optional `qspick`/`gclk`), IRQ completion, optional DMA, runtime PM, and DT match data.
- Integration role: memory-mapped SPI flash access backend for multiple Microchip SoCs; exposes only `spi_controller_mem_ops`, not generic `transfer_one`.
- Risks: controller behavior is highly SoC-variant; address/dummy-cycle special cases are delicate, especially 16-bit address handling and DTR/octal programming. DMA is only used for certain SAMA7G5 data paths and depends on mapped window physical addressing. There is a visible author metadata typo: second `MODULE_AUTHOR` string is missing a closing `>`.
- Study notes: newer controllers use `QSPI_SR2` sync/pad-calibration/DLL state heavily; older path relies on serial-memory mode plus AHB window memcpy. Capability tables at the bottom are the quickest map from compatible string to behavior.

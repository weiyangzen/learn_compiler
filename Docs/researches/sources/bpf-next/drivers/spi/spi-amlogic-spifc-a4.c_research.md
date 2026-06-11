# Research: sources/bpf-next/drivers/spi/spi-amlogic-spifc-a4.c

Source group: `group-003299-09f5f6559989`
Grouped report: `Docs/researches/groups/group-003299-09f5f6559989_research.md`

## `sources/bpf-next/drivers/spi/spi-amlogic-spifc-a4.c`
- Purpose: newer Amlogic flash-controller SPI-mode driver with raw SPI-mem support plus on-host ECC integration for SPI-NAND page operations.
- Important symbols: `struct aml_sfc`, `struct aml_sfc_ecc_cfg`, many `SFC_CMD` encodings, flags like `SFC_HWECC`/`SFC_RAW_RW`, and ECC engine ops.
- Core logic: command/address/dummy phases are pushed into a hardware command FIFO; data moves through DMA-backed data/info buffers; page read/write ops can route through hardware BCH ECC while raw/non-page ops use generic DMA-based raw I/O.
- Dependencies: spi-mem, regmap MMIO, DMA, clock framework, NAND ECC engine registration, SPI-NAND/MTD types, OF match data carrying ECC capability tables.
- Integration role: hybrid SPI flash/SPI-NAND backend that plugs into spi-mem and also registers an on-host NAND ECC engine used by spinand page I/O flows.
- Risks: many mode flags compose behavior, so incorrect `prepare_io_req()` / op classification can send operations down the wrong data path. DMA safety relies on bounce-buffer helpers for alignment/validity. Timeout calculation is heuristic and tied to `bus_rate`.
- Study notes: this file is unusually cross-subsystem: SPI, spi-mem, DMA, MTD, SPI-NAND, and NAND ECC all interact here. The ECC layout exports 2 user bytes plus 14 parity bytes per step.

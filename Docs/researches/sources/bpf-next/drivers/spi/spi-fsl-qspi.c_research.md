# Research: sources/bpf-next/drivers/spi/spi-fsl-qspi.c

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-fsl-qspi.c`
- Purpose: Freescale/NXP QuadSPI SPI-mem controller driver using controller LUTs, IP commands, and AHB-mapped reads.
- Important symbols: `fsl_qspi_supports_op()` validates bus width, dummy cycles, LUT budget, and FIFO/AHB size constraints; `fsl_qspi_prepare_lut()` rewrites LUT entry 15 per operation; `fsl_qspi_exec_op()` chooses AHB read vs IP command path.
- Dependencies: SPI-mem framework, clock/reset APIs, PM QoS for wait-mode quirk, MMIO/IRQ.
- Integration role: exposes only `spi_controller_mem_ops`; this is a flash-oriented controller, not a generic SPI message engine.
- Risks: several SoC quirks materially affect correctness: endian swapping, 4x internal clock requirement, minimum TXFIFO fill, base-address handling, TDH clearing, and clock-disable avoidance. AHB buffer invalidation after writes/offset changes is mandatory to avoid stale reads.
- Study notes: address bytes are encoded into LUT via repeated `LUT_MODE` entries instead of `LUT_ADDR`, because `LUT_ADDR` is documented here as unreliable in some cases.

# Research: sources/bpf-next/drivers/spi/spi-fsl-lib.c

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-fsl-lib.c`
- Purpose: shared helper library for Freescale SPI/eSPI drivers, mostly buffer accessor generation and common probe/platform-data setup.
- Important symbols: generated `mpc8xxx_spi_{tx,rx}_buf_{u8,u16,u32}` helpers; `mpc8xxx_spi_probe()` initializes `struct mpc8xxx_spi`; `of_mpc8xxx_spi_probe()` derives `fsl_spi_platform_data` from DT properties and SoC clock sources.
- Dependencies: platform data types, OF, optional Freescale SoC clock APIs.
- Integration role: common substrate used by `spi-fsl-spi.c` and CPM helpers to avoid duplicating buffer access and probe setup.
- Risks: DT `"mode"` strings drive behavior flags (`cpu-qe`, `qe`, CPM1/CPM2 fallback), so firmware mismatch directly changes transport behavior.
- Study notes: this file is lightweight but central: it standardizes how `struct mpc8xxx_spi` gets populated before the transport-specific code takes over.

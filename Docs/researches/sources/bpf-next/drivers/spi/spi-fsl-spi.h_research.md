# Research: sources/bpf-next/drivers/spi/spi-fsl-spi.h

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-fsl-spi.h`
- Purpose: register layout and bitfield definitions for the classic Freescale SPI controller and the GRLIB variant.
- Important symbols: `struct fsl_spi_reg` maps controller registers including GRLIB-only `cap` and `slvsel`; `SPMODE_*`, `SPIE_*`, `SPIM_*`, and `SPCAP_*` macros drive most of `spi-fsl-spi.c`.
- Dependencies: none beyond basic types; used by main driver and CPM helpers.
- Integration role: hardware contract for the classic Freescale SPI path.
- Risks: `SPMODE_LEN(x)` encoding uses `0` to represent 32-bit words in driver logic, so callers must normalize BPW carefully before programming.
- Study notes: `SPMODE_INIT_VAL` hardcodes a conservative default mode; GRLIB capability fields are only meaningful when the matched device type selects that path.

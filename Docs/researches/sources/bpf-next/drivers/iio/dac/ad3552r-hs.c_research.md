# Research: sources/bpf-next/drivers/iio/dac/ad3552r-hs.c

Source group: `group-001941-2d735b915b71`
Grouped report: `Docs/researches/groups/group-001941-2d735b915b71_research.md`

## `sources/bpf-next/drivers/iio/dac/ad3552r-hs.c`
Purpose: high-speed AD3552R-family platform driver that configures a backend-assisted SPI/DSPI/QSPI + DDR data path for streamed DAC output while still supporting direct register access. Important symbols: `struct ad3552r_hs_state` holds backend ops/cache, `ad3552r_hs_buffer_postenable()` and `_predisable()` switch between simple SPI SDR and streaming DDR modes, `ad3552r_hs_setup()` performs reset/scratchpad/ID/reference/range parsing, and debugfs hooks expose backend data-source switching (`normal` vs `ramp-16bit`). Dependencies: IIO backend API, backend-specific platform data from `ad3552r-hs.h`, shared AD3552R property/math helpers, GPIO reset, debugfs, and firmware child nodes for channel config. Integration role: pairs the DAC with an HDL/IP backend that handles high-rate streaming, unlike the plain SPI driver. Risks: mode sequencing is fragile by design; comments explicitly note that once DDR is enabled, register reads are impossible, so error-unwind order matters a lot. Study notes: read the long header comment first; it explains why probe/setup and buffer enable paths must manage bus mode and target mode separately.

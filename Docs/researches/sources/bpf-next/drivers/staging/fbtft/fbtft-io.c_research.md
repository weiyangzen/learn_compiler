# Research: sources/bpf-next/drivers/staging/fbtft/fbtft-io.c

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fbtft-io.c`
- Purpose: low-level transport helpers for FBTFT over SPI or parallel GPIO buses.
- Important symbols: `fbtft_write_spi()`, `fbtft_write_spi_emulate_9()`, `fbtft_read_spi()`, `fbtft_write_gpio8_wr()`, `fbtft_write_gpio16_wr()`.
- Dependencies/integration: called via `par->fbtftops.write`/`read`; depends on SPI core and gpiod. The 9-bit emulation path expects `par->extra` to be preallocated by `fbtft_probe_common()`.
- Risks: the GPIO write optimization uses `static prev_data`, so state is shared across all callers and the file itself notes only one driver can safely use the optimized path at a time. `fbtft_write_spi_emulate_9()` requires `len % 8 == 0` and interprets the source as `u16` words carrying DC in bit 8.
- Study notes: `fbtft_write_spi_emulate_9()` packs eight 9-bit words into nine bytes; this is ABI-relevant if debugging logic-analyzer traces.

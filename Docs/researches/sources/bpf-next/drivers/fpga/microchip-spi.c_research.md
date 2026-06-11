# Research: sources/bpf-next/drivers/fpga/microchip-spi.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/microchip-spi.c`
- Purpose: FPGA manager driver for Microchip PolarFire programming over slave SPI.
- Important symbols: `struct mpf_priv`, header parser `mpf_ops_parse_header()`, status path `mpf_read_status()/mpf_poll_status()`, program-mode flow `mpf_ops_write_init/write/write_complete`.
- Dependencies: SPI core, FPGA manager framework, OF/SPI matching, unaligned access helpers.
- Integration role: Supports framed bitstream writes (`MPF_SPI_FRAME_SIZE` = 16) and richer image-header parsing through the generic manager framework’s `parse_header` support.
- Risks: Bitstream framing is strict; write rejects sizes not divisible by 16. Header parsing depends on format-specific offsets and 22-bit packed component sizes, so malformed images can misparse.
- Study notes: This is a good example of why `fpga-mgr.c` has `initial_header_size`, `skip_header`, and `parse_header`: the image format is structured, and only the actual bitstream frames are written.

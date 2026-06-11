# Research: sources/bpf-next/drivers/fpga/altera-ps-spi.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/altera-ps-spi.c`
- Purpose: FPGA manager for Altera passive-serial configuration over SPI with GPIO handshaking.
- Important symbols: device timing tables `c5_data` and `a10_data`; GPIOs `nconfig`, `nstat`, optional `confd`; manager ops `write_init`, `write`, `write_complete`.
- Dependencies/config: DT or SPI ID selects timing profile; unsupported `FPGA_MGR_PARTIAL_RECONFIG` is rejected; if `FPGA_MGR_BITSTREAM_LSB_FIRST` is absent, `rev_buf()` bit-reverses payload bytes in-place before `spi_write()`.
- Integration role: bridges the generic FPGA manager framework to SPI-based raw binary programming.
- Risks/study notes: `write()` mutates the input buffer when reversing bits, which is safe only if the framework provides writable memory; completion relies on status/CONF_DONE GPIOs and sends one dummy byte to create extra DCLK edges.

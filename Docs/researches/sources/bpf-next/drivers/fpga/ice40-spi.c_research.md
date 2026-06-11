# Research: sources/bpf-next/drivers/fpga/ice40-spi.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/ice40-spi.c`
- Purpose: FPGA manager driver for Lattice iCE40 over slave SPI with GPIO-managed reset and CDONE monitoring.
- Important symbols: `struct ice40_fpga_priv`, `ice40_fpga_ops_write_init()`, `ice40_fpga_ops_write()`, `ice40_fpga_ops_write_complete()`, speed limits `ICE40_SPI_MAX_SPEED/MIN_SPEED`.
- Dependencies: SPI core, GPIO descriptors, FPGA manager framework, OF/SPI device matching.
- Integration role: Concrete low-level manager implementation plugged into `fpga-mgr.c`; board integration supplies SPI mode/speed and `reset`/`cdone` GPIOs.
- Risks: No partial reconfiguration support. Reset/programming relies on precise bus locking and delays; CDONE checks are strict and fail the load if reset or post-write activation looks wrong.
- Study notes: `write_complete()` sends 49 clock pulses as zero padding to activate the firmware; that device-specific postamble is the important hardware quirk here.

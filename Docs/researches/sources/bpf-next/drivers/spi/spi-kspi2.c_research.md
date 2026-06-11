# Research: sources/bpf-next/drivers/spi/spi-kspi2.c

Source group: `group-003304-40be8ad5162d`
Grouped report: `Docs/researches/groups/group-003304-40be8ad5162d_research.md`

## `sources/bpf-next/drivers/spi/spi-kspi2.c`
- Purpose: KEBA FPGA SPI host driver using an auxiliary bus device and a hardware semaphore (`IN_USE`) for multi-processor sharing.
- Important symbols/config: `struct kspi2` stores mapped registers, derived base clock, a shadowed control register, and a list of child SPI devices to auto-register. `kspi2_inuse_lock()`/`unlock()` manage the semaphore, `kspi2_calc_minimal_divider()` maps requested speed to power-of-two divisors, `kspi2_process_transfer()` does byte-wise polling I/O, and `kspi2_register_devices()` instantiates board-described children.
- Dependencies/integration: depends on `struct keba_spi_auxdev` metadata from the KEBA auxiliary framework, `spi_board_info` arrays supplied by the parent, and the SPI controller prepare/unprepare hardware hooks.
- Risks: only byte-granular transfers are supported (`bits_per_word` must be divisible by 8); chipselect count is set to 255 and child device registration is manual, so integration depends heavily on correct auxiliary metadata; semaphore waits can stall for up to 10 seconds.
- Study notes: the distinctive feature is external arbitration via the controller’s `IN_USE` bit, not Linux locking alone.

# Research: sources/bpf-next/drivers/spi/spi-mpc512x-psc.c

Source group: `group-003305-cdd403819369`
Grouped report: `Docs/researches/groups/group-003305-cdd403819369_research.md`

## `sources/bpf-next/drivers/spi/spi-mpc512x-psc.c`
SPI host using the MPC512x PSC peripheral in SPI mode, abstracting MPC5121 vs MPC5125 register layouts with `psc_addr()` and running transfers through FIFO fill/drain loops plus a TX-empty completion IRQ. Important symbols are `mpc512x_psc_spi_transfer_rxtx()`, controller-state caching in `struct mpc512x_psc_spi_cs`, and the GPIO-descriptor CS handling; visible risks are that data movement is byte-based despite rounded `bits_per_word`, RX completion depends on retry/sleep heuristics, and the controller-specific EOF behavior is intertwined with `cs_change`.

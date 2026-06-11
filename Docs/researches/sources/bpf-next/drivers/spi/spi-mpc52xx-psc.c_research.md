# Research: sources/bpf-next/drivers/spi/spi-mpc52xx-psc.c

Source group: `group-003305-cdd403819369`
Grouped report: `Docs/researches/groups/group-003305-cdd403819369_research.md`

## `sources/bpf-next/drivers/spi/spi-mpc52xx-psc.c`
Older MPC52xx PSC-in-SPI-mode driver with a very similar structure to the MPC512x version but using a fixed `MCLK`, RX-ready/alarm interrupt wakeups, and a simpler register layout. Integration is via `transfer_one_message`, per-device controller state, and OF probe; study `mpc52xx_psc_spi_transfer_rxtx()` and `mpc52xx_psc_spi_port_config()`, and note the hardcoded clock assumptions plus byte-centric transfer logic despite a broader-looking BPW state field.

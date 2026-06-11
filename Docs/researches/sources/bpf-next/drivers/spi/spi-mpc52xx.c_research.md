# Research: sources/bpf-next/drivers/spi/spi-mpc52xx.c

Source group: `group-003305-cdd403819369`
Grouped report: `Docs/researches/groups/group-003305-cdd403819369_research.md`

## `sources/bpf-next/drivers/spi/spi-mpc52xx.c`
Driver for the dedicated MPC52xx SPI block, built around a custom finite-state machine (`idle` / `transfer` / `wait`), a software message queue, optional IRQs or workqueue polling, and manual CS control via GPIO descriptors or register toggling. The main study value is architectural: `mpc52xx_spi_fsm_process()` shows how message sequencing, WCOL retry workarounds, delays, and chip-select lifetimes are coordinated; visible risks are its legacy `host->transfer` path, byte-at-a-time throughput, and direct use of `message->complete()` inside the FSM.

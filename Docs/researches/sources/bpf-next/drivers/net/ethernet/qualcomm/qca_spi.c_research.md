# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/qca_spi.c

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/qca_spi.c`
Purpose: full SPI-backed QCA7000 Ethernet driver, including module params, sync/reset state machine, threaded IRQ/work loop, framing, TX ring management, RX decode, and netdev lifecycle. Important symbols are the SPI burst/legacy I/O helpers, `qcaspi_tx_frame()/transmit()/receive()`, `qcaspi_qca7k_sync()`, `qcaspi_spi_thread()`, `qcaspi_intr_handler()`, netdev ops, and `qca_spi_probe()`. Dependencies span SPI, DT, netdev, kthreads, framing helpers, register helpers, and debug/ethtool support. Risks/study notes: concurrency is nontrivial across IRQ, kthread, and TX queue locks; reset/sync behavior depends on signature polling and module params like `wr_verify`, `qcaspi_pluggable`, and `legacy_mode`.

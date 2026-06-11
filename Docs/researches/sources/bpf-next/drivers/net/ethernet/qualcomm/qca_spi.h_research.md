# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/qca_spi.h

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/qca_spi.h`
Purpose: private data model and constants for the QCA SPI driver. Important symbols are driver version/name, sync state/event constants, `struct tx_ring`, `struct qcaspi_stats`, and `struct qcaspi`. Study notes: `flags` encodes pending interrupt/reset work bits, while `txr.size` tracks buffered bytes rather than packet count.

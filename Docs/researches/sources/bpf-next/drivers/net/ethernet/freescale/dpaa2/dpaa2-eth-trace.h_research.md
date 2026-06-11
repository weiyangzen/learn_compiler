# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth-trace.h

Source group: `group-002449-d47895d9322a`
Grouped report: `Docs/researches/groups/group-002449-d47895d9322a_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth-trace.h`
Purpose: tracepoint definitions for DPAA2 frame descriptors and raw buffer lifecycle. Important symbols: FD event class `dpaa2_eth_fd` with events for TX/RX/XSK/confirmation, and buffer event class `dpaa2_eth_buf` with seeding events for normal and AF_XDP paths. Dependencies/integration: relies on `struct dpaa2_fd` accessors and standard tracepoint macros; intended for inclusion from the main DPAA2 datapath object. Risks: none obvious; event payloads are compact and geared toward low-level datapath debugging. Study notes: unlike DPAA tracepoints, this file also captures raw buffer virtual/DMA addresses and buffer-pool IDs, which is useful for AF_XDP and pool debugging.

# Research: sources/bpf-next/drivers/staging/octeon/ethernet-rx.c

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/octeon/ethernet-rx.c`
- Purpose: RX datapath: POW interrupt/NAPI setup, work dequeue, zero-copy vs copy receive, receive-error handling, and pool refill triggering.
- Key symbols: `oct_rx_group[]`, `cvm_oct_do_interrupt()`, `cvm_oct_check_rcv_error()`, `copy_segments_to_skb()`, `cvm_oct_poll()`, `cvm_oct_napi_poll()`, `cvm_oct_rx_initialize()/shutdown()`.
- Dependencies/integration: uses Octeon POW/SSO/IPD/FPA hardware interfaces plus Linux NAPI and `netif_receive_skb()`. Relies on global `cvm_oct_device[]` mapping ports to netdevs.
- Risks: heavy hardware-specific logic for error codes, segmented buffers, async IOBDMA scratch usage, and group-mask manipulation; zero-copy path assumes FPA-backed single-buffer packets and reuses skb backing memory very carefully.
- Study notes: special preamble-fixup path mirrors the RGMII workaround by software-stripping or nibble-shifting malformed 10 Mbps preambles before accepting packets.

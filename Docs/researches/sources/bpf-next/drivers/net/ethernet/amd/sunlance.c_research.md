# Research: sources/bpf-next/drivers/net/ethernet/amd/sunlance.c

Source group: `group-002387-b06b1ce4deaf`
Grouped report: `Docs/researches/groups/group-002387-b06b1ce4deaf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/sunlance.c`
SPARC/SBUS LANCE driver with two hardware modes: DVMA-backed descriptor/buffer memory and PIO-backed `lebuffer`, plus optional `ledma` integration for burst control and cable auto-selection. Important symbols include `lance_init_ring_dvma/pio`, `init_restart_ledma`, `init_restart_lance`, `lance_rx_*`, `lance_tx_*`, `lance_start_xmit`, `lance_set_multicast`, and `sparc_lance_probe_one`; dependencies span SBUS/OF/platform APIs, DMA, ethtool, and Sun PROM/auxio helpers. Study notes: restart/error handling is deeply hardware-specific, multicast updates may defer via timer until Tx drains, and carrier-loss auto-select can flip between TPE/AUI dynamically on transmit errors.

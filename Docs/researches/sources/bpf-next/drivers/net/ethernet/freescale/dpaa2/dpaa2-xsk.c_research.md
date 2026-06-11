# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-xsk.c

Source group: `group-002451-64da622d4a9e`
Grouped report: `Docs/researches/groups/group-002451-64da622d4a9e_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-xsk.c`
- Purpose: AF_XDP zero-copy support for the DPAA2 Ethernet driver (`dpaa2-eth`), including XDP execution on XSK-backed buffers, dynamic buffer-pool reconfiguration, and XSK TX frame descriptor construction.
- Important symbols/configuration: `dpaa2_eth_setup_consume_func()` rewires RX consume callbacks per channel; `dpaa2_xsk_run_xdp()` runs the active XDP program and handles `PASS/TX/REDIRECT/DROP`; `dpaa2_xsk_enable_pool()/disable_pool()` swap a queue between regular page-backed RX and XSK zero-copy; `dpaa2_xsk_tx()` batches XSK TX descriptors into DPAA2 FDs.
- Dependencies: generic XDP/AF_XDP APIs (`bpf_prog_run_xdp`, `xdp_do_redirect`, `xsk_pool_*`, `xdp_rxq_info_*`), DPAA2 Ethernet helper routines from `dpaa2-eth.h`, and DPNI pool programming via `dpni_set_pools()`.
- Integration role: this file is the bridge between per-queue AF_XDP sockets and the underlying DPNI/DPBP datapath. It reallocates buffer pools per queue/bin, repoints RX handling to an XSK-aware fast path, and translates userspace TX descriptors into scatter-gather FDs acceptable to the hardware.
- Risks/study notes: visible queue-id bounds checks are absent; `dpaa2_xsk_disable_pool()` clears `ch` state but does not visibly compact `priv->bp[]` or decrement `priv->num_bps`, so repeated enable/disable cycles deserve verification; zero-copy is explicitly rejected on WRIOP versions below `3.0.0` and on DPNIs with more than 8 queues.

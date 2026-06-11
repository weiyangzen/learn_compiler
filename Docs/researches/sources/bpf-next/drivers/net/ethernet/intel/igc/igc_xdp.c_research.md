# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_xdp.c

Source group: `group-002518-4dada6fe5775`
Grouped report: `Docs/researches/groups/group-002518-4dada6fe5775_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_xdp.c`
- Purpose: XDP program attachment and AF_XDP zero-copy pool enable/disable for `igc`.
- Important symbols: `igc_xdp_set_prog`, `igc_xdp_enable_pool`, `igc_xdp_disable_pool`, `igc_xdp_setup_pool`.
- Configuration behavior: XDP program transitions may disable RX/TX rings and NAPI before swapping `adapter->xdp_prog`; pool setup DMA-maps the XSK pool and toggles `IGC_RING_FLAG_AF_XDP_ZC` on matching RX/TX rings.
- Dependencies: BPF/XDP core, AF_XDP pool APIs, driver ring control helpers (`igc_disable_rx_ring`, `igc_enable_tx_ring`, `igc_xsk_wakeup`), and netdev state.
- Integration role: small control-plane layer wiring XDP attach/detach and zero-copy queue provisioning into the broader `igc` queue lifecycle.
- Risks: enable/disable sequencing must stay consistent across paired RX/TX rings sharing one NAPI context; failure after DMA map or partial reset can leave queue state inconsistent if not carefully handled.
- Study notes: the key design choice is “reset queues only when XDP capability presence changes”; `need_update` and `needs_reset` are the state gates worth tracking.

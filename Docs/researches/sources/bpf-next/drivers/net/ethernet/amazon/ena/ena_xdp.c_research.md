# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_xdp.c

Source group: `group-002385-5752d34e8874`
Grouped report: `Docs/researches/groups/group-002385-5752d34e8874_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_xdp.c`
- Purpose: ENA XDP support, including XDP queue setup/teardown, XDP TX mapping and completion, program attach/detach, and XDP-specific NAPI polling.
- Important symbols: `ena_xdp_xmit_frame()`, `ena_xdp_xmit()`, `ena_xdp_set()`, `ena_clean_xdp_irq()`, `ena_xdp_register_rxq_info()`, and program exchange helpers.
- Dependencies: built atop `ena_xdp.h`/`ena_netdev.h`; uses core ENA TX submission via `ena_xmit_common()` and standard kernel XDP APIs (`xdp_rxq_info_*`, `xdp_return_frame`, `bpf_prog` plumbing).
- Integration role: extends the ENA queue model by allocating extra TX-only rings for XDP, wiring RX rings to XDP programs, and reusing ENA completion/doorbell infrastructure for XDP_TX and ndo_xdp_xmit.
- Risks: queue-count legality is strict because XDP consumes extra TX rings; attach/detach may force full device down/up; XDP TX queue sharing requires `xdp_tx_lock`; RX multi-buffer XDP is explicitly unsupported and dropped.
- Study notes: the key mental model is that XDP reuses normal RX rings but adds separate TX rings starting at `adapter->xdp_first_ring`.

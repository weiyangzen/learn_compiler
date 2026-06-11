# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfd3/xsk.c

Source group: `group-002604-320b5bdf2ffb`
Grouped report: `Docs/researches/groups/group-002604-320b5bdf2ffb_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfd3/xsk.c`
- Purpose: AF_XDP/NAPI path for NFD3: zero-copy RX, XDP execution, XSK TX completion/submission, and skb fallback for redirected representor traffic.
- Important symbols/config:
  - XDP TX reuse: `nfp_nfd3_xsk_tx_xdp()`.
  - RX main loop: `nfp_nfd3_xsk_rx()`.
  - skb fallback for non-local portid traffic: `nfp_nfd3_xsk_rx_skb()`.
  - TX completion/submission: `nfp_nfd3_xsk_complete()`, `nfp_nfd3_xsk_tx()`, `nfp_nfd3_xsk_tx_free()`.
  - Poll entry: `nfp_nfd3_xsk_poll()`.
- Dependencies: AF_XDP pool APIs, XDP core helpers, `nfd3.h` descriptors, generic `nfp_net_xsk` helpers, and `nfp_app_dev_get()` for redirected packets/control messages.
- Integration role: specialized datapath when an XSK pool is attached; it bypasses normal skb allocation for the main RX/TX data path but still interoperates with control traffic and representor delivery.
- Risks:
  - AF_XDP mode assumes dynamic metadata layout and manually mutates `xdp->data`; parser/metadata errors directly affect packet bounds.
  - Completion logic distinguishes reused RX buffers from user TX descriptors via `is_xsk_tx`; mistakes here would break buffer recycling/accounting.
  - Non-zero `meta.portid` packets are copied into skbs, reducing zero-copy behavior for redirected traffic.
- Study notes: compare with `dp.c` RX/XDP path; the control flow is similar, but ownership is through XSK buffers instead of page frags.

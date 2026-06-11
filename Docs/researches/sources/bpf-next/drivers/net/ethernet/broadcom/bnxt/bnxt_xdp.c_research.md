# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_xdp.c

Source group: `group-002415-42cc07174ba8`
Grouped report: `Docs/researches/groups/group-002415-42cc07174ba8_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_xdp.c`
- Purpose: XDP fast path for BNXT, covering RX-side XDP execution, XDP_TX/XDP_REDIRECT transmit descriptor setup, XDP program attach/detach, RX-hash export, and XDP-aware skb construction.
- Important symbols: `bnxt_xmit_bd()`, `bnxt_tx_int_xdp()`, `bnxt_rx_xdp()`, `bnxt_xdp_xmit()`, `bnxt_xdp()`, `bnxt_xdp_set()`, `bnxt_xdp_buff_init()`, `bnxt_xdp_buff_frags_free()`, `bnxt_xdp_build_skb()`, `bnxt_xdp_rx_hash()`.
- Dependencies: Linux XDP/BPF core APIs, page-pool helpers, BNXT ring/doorbell abstractions, DMA mapping APIs, and completion metadata formats from `linux/bnxt/hsi.h`.
- Integration role: reuses BNXT TX/RX rings for XDP operations. RX runs the BPF program, can recycle/reuse page-backed buffers, and can redirect or bounce packets back through the TX ring. TX completion recycles redirect frames or RX pages accordingly.
- Configuration/behavior constraints: XDP setup is rejected if MTU exceeds `BNXT_MAX_PAGE_MODE_MTU` without frag-capable XDP, if HDS is enabled, or if RX/TX rings are not combined (`BNXT_FLAG_SHARED_RINGS`). Enabling XDP changes ring counts and requires NIC reopen if the device is running.
- Risks: ring producer/consumer handling is subtle and interleaves RX and TX ownership; `bnxt_rx_xdp()` conditionally suppresses RX producer updates based on TX availability; XDP frags require careful page recycling on every action path.
- Study notes: the critical path is `bnxt_rx_xdp()`: run program, decide action, handle buffer ownership, and schedule TX doorbells/events. `bnxt_xmit_bd()` is the low-level descriptor writer shared by XDP_TX and redirect transmit.

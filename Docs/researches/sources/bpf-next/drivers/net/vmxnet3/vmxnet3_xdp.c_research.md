# Research: sources/bpf-next/drivers/net/vmxnet3/vmxnet3_xdp.c

Source group: `group-002715-9a12cace6b2e`
Grouped report: `Docs/researches/groups/group-002715-9a12cace6b2e_research.md`

## `sources/bpf-next/drivers/net/vmxnet3/vmxnet3_xdp.c`
- Purpose: vmxnet3 XDP support, including program attach/detach, XDP_TX/REDIRECT/PASS processing, page-pool-backed RX handling, and ndo-based XDP transmit.
- Important symbols/config: `vmxnet3_xdp_set`, `vmxnet3_xdp`, `vmxnet3_xdp_xmit`, `vmxnet3_xdp_xmit_frame`, `vmxnet3_run_xdp`, `vmxnet3_process_xdp`, `vmxnet3_process_xdp_small`, `vmxnet3_build_skb`, and `vmxnet3_xdp_get_tq`.
- Dependencies/integration: relies on queue/ring internals from `vmxnet3_int.h`, page-pool DMA ownership, and driver reset/recreate helpers from `vmxnet3_drv.c`. RX completion in the main driver dispatches into this file when SOP/EOP and XDP conditions match.
- Risks: toggling XDP can force device quiesce, RX queue destruction, and recreation; error paths must not leak pages or leave state bits stale. `XDP_PASS` must rebuild SKBs correctly after BPF-adjusted offsets/lengths. TX uses both mapped userspace-style XDP frames and page-pool-backed frames, so DMA handling differs by path.
- Study notes: the most useful mental split is control plane (`vmxnet3_xdp_set`) versus dataplane (`vmxnet3_run_xdp` and the two `process_xdp*` helpers). Note the explicit LRO incompatibility and MTU cap enforcement.

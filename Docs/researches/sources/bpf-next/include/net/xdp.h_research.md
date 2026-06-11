# Research: sources/bpf-next/include/net/xdp.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/xdp.h`

- Purpose: central XDP core definitions for buffer/frame memory models, RXQ metadata, fragment handling, frame conversion, memory registration, metadata kfuncs, and program execution.
- Important symbols/configuration: `enum xdp_mem_type`, `struct xdp_rxq_info`, `xdp_buff`, `xdp_frame`, fragment flags `XDP_FLAGS_*`, helpers for init/prepare/length/frag attach, conversion helpers between `xdp_buff`, `xdp_frame`, and `skb`, memory registration APIs, metadata enums/macros, RSS hash type enum, and `bpf_prog_run_xdp()`.
- Dependencies: BPF program dispatch, page_pool, skb shared-info layout, netdevice feature flags, optional `CONFIG_NET` support for metadata kfunc registration/feature flags.
- Integration role: this is the core internal contract between NIC drivers, page-pool/memory providers, AF_XDP, and BPF/XDP execution.
- Risks/study notes: tailroom reservation and `skb_shared_info` layout are critical invariants; fragment APIs can silently fail on `MAX_SKB_FRAGS`; little-endian micro-optimization in `xdp_init_buff()` depends on struct packing assumptions; driver misuse of `data_meta` or missing tailroom is explicitly treated as a bug.

# Research: sources/bpf-next/include/uapi/linux/if_xdp.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/if_xdp.h`
- Purpose: AF_XDP socket/UMEM/ring ABI.
- Important symbols: bind flags `XDP_SHARED_UMEM`, `XDP_COPY`, `XDP_ZEROCOPY`, `XDP_USE_NEED_WAKEUP`, `XDP_USE_SG`; socket address `sockaddr_xdp`; ring layout structs `xdp_ring_offset`, `xdp_mmap_offsets`; socket options `XDP_*`; `xdp_umem_reg`, `xdp_statistics`, `xdp_options`; `xsk_tx_metadata`; `xdp_desc`; per-descriptor bits `XDP_PKT_CONTD`, `XDP_TX_METADATA`.
- Dependencies/integration: standalone types header for AF_XDP userspace libraries and drivers; integrates with XDP program attachment defined elsewhere.
- Risks: mmap offsets and descriptor semantics are ABI-critical; multibuffer support depends on `XDP_USE_SG`/`XDP_PKT_CONTD`. TX metadata is an overlay contract between userspace and driver, so offload support is feature- and mode-dependent.
- Study notes: model it as four shared rings plus UMEM registration; zero-copy vs copy mode is a negotiated runtime property, not just a requested flag.

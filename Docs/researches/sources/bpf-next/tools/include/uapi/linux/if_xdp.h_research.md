# Research: sources/bpf-next/tools/include/uapi/linux/if_xdp.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/if_xdp.h`
Purpose: AF_XDP socket UAPI covering socket address format, mmap offsets, UMEM registration, ring layout, statistics, options, and Tx metadata offloads. Important symbols are `struct sockaddr_xdp`, `xdp_mmap_offsets`, `xdp_umem_reg`, `xdp_desc`, `xsk_tx_metadata`, and flags like `XDP_SHARED_UMEM`, `XDP_USE_NEED_WAKEUP`, `XDP_TXMD_FLAGS_*`, `XDP_PKT_CONTD`, and `XDP_TX_METADATA`; dependency is `linux/types.h`. Integration role: this is the complete memory-layout contract between userspace AF_XDP libraries/apps and the kernel rings. Risks/study notes: ring offsets and flags are ABI-critical, multi-buffer support is opt-in (`XDP_USE_SG`/`XDP_PKT_CONTD`), and Tx metadata overlays request/completion fields in one union.

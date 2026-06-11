# Research: sources/bpftrace/src/stdlib/include/linux/if_xdp.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/if_xdp.h`
- Purpose: UAPI for AF_XDP sockets, UMEM registration, ring layout, descriptor format, and optional TX metadata offloads.
- Important symbols: socket flags (`XDP_SHARED_UMEM`, `XDP_COPY`, `XDP_ZEROCOPY`, `XDP_USE_NEED_WAKEUP`, `XDP_USE_SG`), `struct sockaddr_xdp`, ring offset structs, socket option numbers (`XDP_MMAP_OFFSETS`, `XDP_RX_RING`, etc.), `struct xdp_umem_reg`, `xdp_statistics`, `xdp_options`, mmap offsets (`XDP_PGOFF_*`), `struct xsk_tx_metadata`, `struct xdp_desc`, `XDP_PKT_CONTD`, `XDP_TX_METADATA`.
- Dependencies: `linux/types.h`.
- Integration role: defines the shared memory/ring ABI between userspace packet processing and kernel XDP/driver paths.
- Risks/study notes: zero-copy, scatter-gather, and TX metadata are opt-in and capability-sensitive; descriptor `options` bits change packet interpretation, so ring consumers must coordinate feature negotiation carefully.

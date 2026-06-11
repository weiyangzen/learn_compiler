# Research: sources/bpf-next/include/net/xdp_sock_drv.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/xdp_sock_drv.h`

- Purpose: driver integration API for AF_XDP zero-copy pools, buffer allocation, DMA mapping, and TX metadata extraction.
- Important symbols/configuration: chunk-size minimums, `NETDEV_XDP_ACT_XSK`, `struct xsk_cb_desc`, many `xsk_*` helpers under `CONFIG_XDP_SOCKETS` for pool sizing, DMA mapping, buffer alloc/free, multi-buffer fragment chaining, metadata validation/access, and need-wakeup state.
- Dependencies: `xdp_sock.h`, `xsk_buff_pool.h`, driver DMA APIs, `xdp_buff_xsk` container layout.
- Integration role: the concrete driver-side façade over the lower-level `xp_*` pool primitives.
- Risks/study notes: multi-buffer handling uses a pool-owned `xskb_list`, so frag ordering/lifetime must be respected; `xsk_buff_free()` drains frag list if head has frags; TX metadata validation only checks flag bits and otherwise drops invalid metadata silently.

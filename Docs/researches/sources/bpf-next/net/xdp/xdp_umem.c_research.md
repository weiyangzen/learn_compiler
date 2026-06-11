# Research: sources/bpf-next/net/xdp/xdp_umem.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/xdp/xdp_umem.c`
- Purpose: registration, page pinning, accounting, mapping, refcounting, and teardown of AF_XDP UMEM.
- Important symbols/config: `xdp_umem_reg()` validates `struct xdp_umem_reg` fields, flags, chunk sizing, headroom, metadata length, and pins long-term user pages; `xdp_umem_create()` allocates an ID via `ida`; `xdp_put_umem()` optionally defers destruction to workqueue context.
- Dependencies/integration: used by `xsk.c` socket option `XDP_UMEM_REG` and by `xsk_buff_pool.c` for pool creation/DMA mapping.
- Risks/study notes: strict validation around alignment, power-of-two chunking, metadata, and memlock accounting is critical because pinned long-term pages are expensive and security-sensitive.

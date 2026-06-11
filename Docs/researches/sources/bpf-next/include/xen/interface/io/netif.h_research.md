# Research: sources/bpf-next/include/xen/interface/io/netif.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/io/netif.h`
Purpose: Xen network frontend/backend ABI for TX/RX rings, control ring, offloads, multiqueue, hashing, multicast control, and XDP headroom hints. Important symbols are `XEN_NETIF_NR_SLOTS_MIN`, control-hash type/algorithm constants, optional `xen_netif_toeplitz_hash`, control request/response structs and statuses, `xen_netif_{tx,rx}_{request,response}`, `xen_netif_extra_info`, `XEN_NET{T,R}XF_*` flags, `DEFINE_RING_TYPES` for control/TX/RX, and `XEN_NETIF_RSP_*`; dependencies are `ring.h`, `grant_table.h`, and optional `XEN_NETIF_DEFINE_TOEPLITZ`. Risks/study notes: legacy frontend compatibility drives several constraints, extra-info descriptors overlay normal ring slots, Linux netfront compatibility requires RX responses to stay in request-slot order, and most advanced behavior is gated by XenStore feature nodes rather than by structure versioning.

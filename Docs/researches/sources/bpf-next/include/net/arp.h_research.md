# Research: sources/bpf-next/include/net/arp.h

Source group: `group-003830-2514c8d86458`
Grouped report: `Docs/researches/groups/group-003830-2514c8d86458_research.md`

## `sources/bpf-next/include/net/arp.h`
- Purpose: internal ARP neighbor-table API and helpers for IPv4 neighbor lookup/confirmation and packet creation/transmission.
- Important symbols: global `arp_tbl`; `arp_hashfn()` mixes IPv4 key with device pointer hash; `__ipv4_neigh_lookup_noref()`, `__ipv4_neigh_lookup()`, `__ipv4_confirm_neigh()`; exported send/create/xmit/ioctl/init/invalidate helpers.
- Dependencies/integration: layered on the generic neighbour subsystem and `net_device`; special-cases loopback/point-to-point by normalizing key to `INADDR_ANY`.
- Risks/study notes: lookup helpers rely on RCU and refcount discipline. `CONFIG_INET` gates the real lookup path; callers in non-IPv4 builds only get `NULL`.

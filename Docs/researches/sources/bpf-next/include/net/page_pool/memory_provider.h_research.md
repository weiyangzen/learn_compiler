# Research: sources/bpf-next/include/net/page_pool/memory_provider.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/page_pool/memory_provider.h`
- Purpose: extension API for plugging alternate memory providers into page pools and binding them to RX queues.
- Important symbols: `struct memory_provider_ops` with alloc/release/init/destroy/netlink fill/uninstall callbacks; `netif_mp_open_rxq`, `netif_mp_close_rxq`; helpers to annotate `net_iov` and to place accounted `netmem` into the pool allocation cache.
- Dependencies: `netmem`, `page_pool/types.h`, netdevice RX queue types, netlink extack, skbuff.
- Integration role: lets page_pool serve memory not backed by normal page allocator semantics, while still integrating with driver RX queues and page-pool cache accounting.
- Risks/study notes: `net_mp_netmem_place_in_cache()` is explicitly restricted to provider allocation paths and assumes caller already ensured cache capacity.

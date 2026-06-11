# Research: sources/bpf-next/net/core/devmem.c

Source group: `group-004047-d4c5390065c8`
Grouped report: `Docs/researches/groups/group-004047-d4c5390065c8_research.md`

## `sources/bpf-next/net/core/devmem.c`
- Purpose: implements dma-buf backed “device memory” bindings for networking, including allocation/free of `net_iov` objects, dmabuf-to-RX-queue binding, TX-path lookup by virtual address, and page-pool memory-provider hooks.
- Core objects: global xarray `net_devmem_dmabuf_bindings`; `net_devmem_dmabuf_binding` lifecycle managed by `percpu_ref`; genpool-backed chunk management with `dmabuf_genpool_chunk_owner`; provider ops `dmabuf_devmem_ops`.
- Binding flow: `net_devmem_bind_dmabuf()` attaches and maps a dma-buf to a DMA device, builds a genpool from DMA SG chunks, creates `net_iov` arrays for each chunk, optionally builds `tx_vec` for `DMA_TO_DEVICE`, allocates a global binding ID, and links the binding into the netlink socket’s binding list.
- Queue integration: `net_devmem_bind_dmabuf_to_queue()` opens a queue memory provider via `netif_mp_open_rxq()` and records the RX queue in `binding->bound_rxqs`; `net_devmem_unbind_dmabuf()` erases the global ID, waits for in-flight lookups with `synchronize_net()`, closes bound RX queues, and kills the ref.
- TX/RX memory-provider integration: `mp_dmabuf_devmem_init()` disables DMA sync in the page pool, `alloc_netmems` allocates page-sized `net_iov`s from the genpool, and `release_netmem` returns them without letting page-pool core free underlying memory.
- Dependencies: dma-buf, genalloc, page-pool internals, RX queue memory-provider APIs, routing/socket state for TX binding validation, and netdev locking assertions during uninstall.
- Risks/study notes: memory ownership is subtle. `binding->dev` can be nulled during uninstall, `tx_vec` exists only for TX bindings, and refcounts must cover net_iovs that survive in the TX path. The implementation assumes PAGE_SIZE chunking and a dense page-indexed `tx_vec`, which simplifies mapping but constrains granularity.

# Research: sources/bpf-next/include/net/netmem.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netmem.h`
Defines the network-memory abstraction over normal pages and provider-backed `net_iov` objects, including the overlaid `netmem_desc`, tagged `netmem_ref`, conversion/refcount/DMA helpers, and layout `static_assert`s against `struct page`. This file is highly ABI-sensitive: it relies on exact field offsets in `struct page`, LSB pointer tagging for `NET_IOV`, and distinct lifetime semantics for page-backed versus provider-backed memory, so the unsafe conversion helpers are only valid when the backing type is already known.

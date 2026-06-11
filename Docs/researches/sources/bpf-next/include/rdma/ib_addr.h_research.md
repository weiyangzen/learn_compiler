# Research: sources/bpf-next/include/rdma/ib_addr.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/ib_addr.h`
Purpose: RDMA address-resolution and IP/GID translation API, covering both synchronous helpers and async resolution. Important symbols: `struct rdma_dev_addr`, `rdma_translate_ip()`, `rdma_resolve_ip()`, `rdma_addr_cancel()`, address-size helpers, and many inline conversions for PKey/MGID/SGID/DGID, IPv4/IPv6 <-> GID, VLAN, multicast MAC, link-local MAC, and IBoE MTU derivation. Dependencies/integration: bridges Linux netdev/IP stack types with RDMA verbs types (`ib_gid_attr`, `ib_gid`, transport/network enums), so it sits on the boundary between net namespace routing and RDMA path selection. Risks are address-family assumptions, transport-specific caveats called out in comments (RoCE vs IB/iWARP), and subtle offsets like `rdma_addr_gid_offset()` depending on `ARPHRD_INFINIBAND`; study note: the inline helpers are dense protocol encoding rules worth reading alongside actual call sites.

# Research: sources/bpf-next/drivers/infiniband/core/lag.c

Source group: `group-001966-cf0772dac51c`
Grouped report: `Docs/researches/groups/group-001966-cf0772dac51c_research.md`

## `sources/bpf-next/drivers/infiniband/core/lag.c`
- Purpose: choose a transmit slave for RoCE over bonded/LAG netdevices by hashing a synthetic UDP/IP/Ethernet packet derived from RDMA address-handle attributes.
- Important symbols/configuration: `rdma_build_skb()` constructs minimal L2/L3/L4 headers; `rdma_get_xmit_slave_udp()` calls `netdev_get_xmit_slave()`; public helpers `rdma_lag_get_ah_roce_slave()` and `rdma_lag_put_ah_roce_slave()`.
- Dependencies: AH/GID cache data (`sgid_attr`, `dmac`, flow label), bonding helpers (`netif_is_bond_master`, `netdev_get_xmit_slave`), RoCE v2 UDP port constant, GID-to-L2 helper `rdma_read_gid_l2_fields()`.
- Integration role: lets RDMA providers/core map a RoCE AH onto the same slave-selection logic the net stack would use for a bonded uplink, preserving hashing consistency.
- Risks: only applies to RoCE UDP encapsulation with nonzero flow label; otherwise returns `NULL`. Packet headers are synthetic and only as complete as needed for hashing, so callers should not treat the SKB as a real transmit buffer.
- Study notes: master netdev comes from the SGID’s bound netdev. If that netdev is not a bond master, no slave override is returned.

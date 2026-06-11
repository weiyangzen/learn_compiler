# Research: sources/bpf-next/include/rdma/lag.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/lag.h`
- Purpose: small interface for RDMA link aggregation slave selection for RoCE address handles.
- Important symbols: `enum rdma_lag_flags`, `rdma_lag_get_ah_roce_slave`, `rdma_lag_put_ah_roce_slave`.
- Dependencies: `net/lag.h`; forward-declares `ib_device` and `rdma_ah_attr`.
- Integration role: lets RDMA code choose and reference a transmit slave netdev for a RoCE AH, tying address-handle routing to network LAG state.
- Risks: lifetime of the returned `net_device` matters; callers must pair get/put correctly.
- Study notes: usage likely appears in RoCE AH creation or send path code where `xmit_slave` is populated.

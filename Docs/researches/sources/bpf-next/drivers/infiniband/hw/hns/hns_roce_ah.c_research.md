# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_ah.c

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_ah.c`
Purpose: creates and queries address handles (`AH`) for HNS RoCE.

Important symbols: `get_ah_udp_sport()` chooses a random UDP source port when flow label is zero, otherwise derives it from flow label. `hns_roce_create_ah()` populates `struct hns_roce_av`, handles DSCP-to-priority mapping for RoCEv2 UDP encapsulation, validates SL via `check_sl_valid()`, optionally returns userspace metadata, and records VLAN info on HIP08. `hns_roce_query_ah()` reconstructs `rdma_ah_attr`.

Dependencies: RDMA core address/GID helpers, `hns_roce_device.h`, `hns_roce_hw_v2.h`, and hardware callback `hw->get_dscp()`.

Integration role: translates generic RDMA AH attributes into the device-specific address vector consumed by QPs.

Risks/study notes: HIP08 rejects userspace AH creation (`-EOPNOTSUPP` when `udata` present). SL may be rewritten from DSCP priority under DSCP TC mode, so observed SL is not always the caller’s original SL. Error path increments `HNS_ROCE_DFX_AH_CREATE_ERR_CNT`.

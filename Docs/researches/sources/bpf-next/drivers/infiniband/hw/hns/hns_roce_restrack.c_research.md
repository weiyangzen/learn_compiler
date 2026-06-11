# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_restrack.c

Source group: `group-001989-6ace521efa5e`
Grouped report: `Docs/researches/groups/group-001989-6ace521efa5e_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_restrack.c`
- Purpose: resource-tracking introspection hooks for CQ/QP/MR/SRQ objects via RDMA netlink.
- Important symbols/configuration: `hns_roce_fill_res_*_entry()` export concise driver fields; `*_raw()` variants query hardware context blobs and publish them in `RDMA_NLDEV_ATTR_RES_RAW`.
- Dependencies: requires restrack/netlink helpers and optional HW query callbacks such as `query_cqc`, `query_qpc`, `query_sccc`, `query_mpt`, `query_srqc`.
- Integration role: diagnostic surface only, attached through `hns_roce_dev_restrack_ops` in device registration.
- Risks: raw exports are hardware-structure dependent and only as good as query callback availability; DIP congestion uses `dip_idx` instead of `qpn` for SCCC lookup, which is a subtle special case.
- Study notes: good file for understanding what the driver authors consider the key observable per-resource fields without reading all fast-path code.

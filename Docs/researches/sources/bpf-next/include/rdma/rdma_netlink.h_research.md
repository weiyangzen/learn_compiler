# Research: sources/bpf-next/include/rdma/rdma_netlink.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/rdma_netlink.h`
- Purpose: internal RDMA netlink registration and messaging interface.
- Important symbols: `struct rdma_nl_cbs`, `enum rdma_nl_flags`, `MODULE_ALIAS_RDMA_NETLINK`, registration APIs (`rdma_nl_register`, `rdma_nl_unregister`), message helpers (`ibnl_put_msg`, `ibnl_put_attr`), send helpers (`rdma_nl_unicast`, `rdma_nl_multicast`, etc.), event notifier `rdma_nl_notify_event`, and `struct rdma_link_ops`.
- Dependencies: `linux/netlink.h`, `uapi/rdma/rdma_netlink.h`, and `rdma/ib_verbs.h`.
- Integration role: this is the dispatcher layer for RDMA netlink families and RDMA link plugins. Other RDMA subsystems register command tables or link operations here.
- Risks: callback tables are index-driven, so mismatches between uAPI op numbering and registered tables can break control-plane behavior. Permission enforcement is coarse via `RDMA_NL_ADMIN_PERM`.
- Study notes: the design mirrors generic kernel netlink subsystems: per-client callback tables plus helper routines for message construction and delivery.

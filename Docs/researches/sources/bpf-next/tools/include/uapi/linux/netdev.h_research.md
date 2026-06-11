# Research: sources/bpf-next/tools/include/uapi/linux/netdev.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/netdev.h`
Purpose: auto-generated generic-netlink UAPI for the `netdev` family, focused on XDP, page pools, NAPI, queue stats, DMA-buf, and queue binding/creation. Important symbols are family identifiers, feature enums (`netdev_xdp_act`, `netdev_xdp_rx_metadata`, `netdev_xsk_flags`), attribute enums for each object type (`NETDEV_A_*`), command enums (`NETDEV_CMD_*`), and multicast group names; there are no includes because it is pure constant schema. Integration role: this is a generated machine-readable netlink ABI corresponding to `Documentation/netlink/specs/netdev.yaml`. Risks/study notes: values are attribute/command IDs rather than ordinary enums, and because the header is generated, manual edits are explicitly disallowed.

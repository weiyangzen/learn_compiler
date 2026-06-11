# Research: sources/bpf-next/include/scsi/iscsi_if.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/scsi/iscsi_if.h`
- Purpose: shared user/kernel netlink ABI for iSCSI control-plane messaging, parameter exchange, CHAP/flashnode operations, path updates, and statistics.
- Important symbols: large `enum iscsi_uevent_e` for user->kernel and kernel->user messages; `struct iscsi_uevent` is the central tagged union; numerous parameter enums (`iscsi_param`, `iscsi_host_param`, `iscsi_net_param`, `iscsi_iface_param`, `iscsi_flashnode_param`) and stats structs (`iscsi_stats`, `iscsi_offload_host_stats`) define payload schemas.
- Dependencies/integration: layered on `iscsi_proto.h`, IPv4/IPv6 socket types, and the netlink control path used by `iscsid`/offload transports.
- Risks: the ABI is large and union-heavy; message interpretation depends entirely on `type`. Compatibility constraints are visible in comments, e.g. `iscsi_path` being appended after `iscsi_uevent` to avoid changing the main struct size.
- Study notes: separate transport-control events from parameter namespaces when reading this file; it mixes session/conn control, network config, discovery, boot/flashnode management, and stats.

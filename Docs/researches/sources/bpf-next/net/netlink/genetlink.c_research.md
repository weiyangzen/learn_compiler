# Research: sources/bpf-next/net/netlink/genetlink.c

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/netlink/genetlink.c`
Implements Generic Netlink on top of core netlink: family registration, command lookup/validation, multicast group allocation, per-socket family private storage, request dispatch, dump handling, and controller notifications. This is the kernel’s higher-level typed netlink framework.

Important symbols/configuration: global `genl_mutex`, `cb_lock`, `genl_fam_idr`, multicast bitmap state, `genl_register_family()` / `genl_unregister_family()`, `genlmsg_put()`, `genl_rcv()`, `genl_family_rcv_msg()`, `genl_get_cmd*()` resolution for legacy/full/small/split ops, and the built-in controller family `genl_ctrl`. `genl_ctrl_ops` exposes `CTRL_CMD_GETFAMILY` and `CTRL_CMD_GETPOLICY`, including policy advertisement.

Dependencies/integration: sits on `NETLINK_GENERIC` created by `netlink_kernel_create()` in per-net init, uses `af_netlink.c` dump engine and multicast-group resizing helpers, and relies on `policy.c` for policy dump state/writeout. Controller notifications fan out with `genlmsg_multicast_allns()` / `_netns()` depending on `family->netnsok`.

Risks/study notes: registration and teardown ordering are subtle, especially `cb_lock` vs `genl_mutex` and waiting on `genl_sk_destructing_cnt` before freeing family socket-private state. Command lookup compatibility is a major study area: legacy `genl_ops`, `small_ops`, and new `split_ops` are all normalized into split-op execution paths.

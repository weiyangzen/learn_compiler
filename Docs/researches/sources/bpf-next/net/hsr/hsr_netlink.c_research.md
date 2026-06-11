# Research: sources/bpf-next/net/hsr/hsr_netlink.c

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/hsr/hsr_netlink.c`
Implements both RTNL link creation for `hsr` devices and a generic-netlink control/status channel for node/ring events. Key pieces are `hsr_policy`, `hsr_newlink()` validation of slave/interlink/protocol/version combinations, `hsr_fill_info()` export of runtime config, async notifications `hsr_nl_ringerror()`/`hsr_nl_nodedown()`, and query handlers `hsr_get_node_status()`/`hsr_get_node_list()`. It depends on `hsr_main.h`, device/frame registry helpers, rtnetlink/genetlink, and integrates userspace management with the internal node database and port model. Risks: many error paths depend on RCU lifetime and skb/nla sizing; node-list dumping restarts on `-EMSGSIZE`, and `genlmsg_multicast()` return values are ignored for notifications.

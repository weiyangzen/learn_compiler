# Research: sources/bpf-next/drivers/connector/connector.c

Source group: `group-001213-6160f8c4c799`
Grouped report: `Docs/researches/groups/group-001213-6160f8c4c799_research.md`

## `sources/bpf-next/drivers/connector/connector.c`
Core generic connector transport over netlink. Important pieces are `cn_netlink_send_mult()`/`cn_netlink_send()`, receive path `cn_rx_skb()` plus `cn_call_callback()`, access-control hooks `cn_bind()`/`cn_release()`, callback registration wrappers, and subsystem init/exit that create the netlink socket and `/proc/net/connector`; it depends on netlink internals, connector queue code, procfs, and socket callbacks. Integration role is the shared kernel/userspace messaging substrate used by connector clients like `cn_proc`. Risks/study notes: group lookup for outbound messages depends on registered callbacks unless caller supplies `portid`/`group`, callback invocation is synchronous in receive context, and non-root access is specially allowed only for the proc-events multicast group.

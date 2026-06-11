# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_config.c

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_config.c`
Purpose: RMNET control plane for registering real devices, creating/deleting logical RMNET links, managing MUX IDs, bridge mode, notifier cleanup, and rtnetlink operations. Important symbols are `rmnet_register_real_device()`, `rmnet_unregister_real_device()`, `rmnet_newlink()/dellink()/changelink()`, bridge helpers, notifier callback, `rmnet_link_ops`, `rmnet_get_port_*()`, and `rmnet_get_endpoint()`. Dependencies include rtnetlink/netdevice APIs plus unseen helpers from `rmnet_vnd`, `rmnet_handlers`, `rmnet_private`, and `rmnet_map`. Risks/study notes: lifecycle is sensitive to RTNL and RCU rules; registration/unregistration paths mix upper-device links, rx handlers, and endpoint hash membership, so ordering bugs would be costly.

# Research: sources/bpf-next/drivers/net/wwan/wwan_core.c

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/wwan_core.c`
- Purpose: Generic Linux WWAN framework core. Manages WWAN device objects, WWAN port character devices/GNSS devices, shared parent WWAN devices, rtnetlink WWAN link creation, default-link creation, TX/RX buffering, and port file operations.
- Important symbols: `struct wwan_device`, `struct wwan_port`, `wwan_create_port()/wwan_remove_port()`, `wwan_register_ops()/wwan_unregister_ops()`, port fops, `wwan_port_rx()`, `wwan_port_txon()/txoff()`, rtnl ops `wwan_rtnl_link_ops`.
- Dependencies/integration: Provides the infrastructure consumed by `t7xx_netdev.c`, `t7xx_port_wwan.c`, and the simulator `wwan_hwsim.c`. Also integrates optional GNSS and debugfs.
- Risks: Device/port lifetime is refcounted and globally serialized by `wwan_register_lock`; misuse can leak WWAN devices or race netdev teardown. Writes fragment user payload into SKB chains based on `frag_len`/`headroom_len`, so backend port implementations must accept that layout.
- Study notes: Distinguish two API layers: WWAN ops create/manage packet-data netdevs, WWAN ports expose character/GNSS endpoints.

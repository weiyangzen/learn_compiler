# Research: sources/bpf-next/net/dsa/dsa.c

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dsa/dsa.c`
- Purpose: main DSA core for topology discovery, tree/switch/port lifecycle, CPU-port/tagger selection, conduit setup, workqueue management, and module init/exit.
- Important symbols: global `dsa_tree_list`, `dsa2_mutex`, `dsa_owq`; tree helpers (`dsa_tree_*`), switch registration (`dsa_register_switch`, `dsa_unregister_switch`, `dsa_switch_shutdown`), bridge/LAG mapping helpers, and module init registering packet handler, notifier, and rtnl link ops.
- Dependencies/integration: ties together `conduit`, `devlink`, `netlink`, `port`, `switch`, `tag`, `user`, OF/platform-data parsing, raw notifiers, MDIO, and RTNL.
- Behavior: parses topology from DT or platform data, builds `dsa_switch_tree`/`dsa_port` objects, sets routing tables from `link` phandles, enforces one tag protocol per tree, sets up switches before ports and conduits, and tears everything down in reverse order.
- Risks/study notes: setup ordering is critical; tree setup can return success-but-incomplete when DSA links are not all discoverable yet; bridge numbering is limited by `BITS_PER_LONG`; changing tag protocol is blocked while user/conduit interfaces are up; shutdown explicitly unlinks user devices from conduits to avoid reboot deadlocks on netdev refs.

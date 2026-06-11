# Research: sources/bpf-next/net/dsa/user.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/user.c`
Purpose: main implementation of DSA user-facing netdevices. It creates/destroys user ports, manages PHY/phylink, TX path/tagger hookup, VLAN/FDB/MDB offload coordination, tc offload, notifier handling, MTU normalization, DCB, timestamping, and conduit/LAG/bridge topology reactions.

Important symbols/configuration: `struct dsa_switchdev_event_work` and `struct dsa_standalone_event_work` queue asynchronous FDB/MDB/host-address work; `dsa_user_xmit()` is the hot TX path that stamps, ensures writable head/tail, invokes `p->xmit`, then enqueues to the conduit. `dsa_user_setup_tagger()` copies tagger headroom/tailroom/xmit ops from the CPU port; `dsa_user_create()` allocates/registers the netdevice and wires phylink; `dsa_user_change_conduit()`, `dsa_user_change_mtu()`, and notifier handlers implement live topology and conduit migration. Switchdev handlers split between blocking object/attribute operations and async FDB events.

Dependencies/integration: this is a central DSA-core file. It depends on conduit/port/switch/tag/user helpers, phylink, switchdev, netdevice notifier APIs, tc flower/matchall, VLAN core, bridge/LAG/HSR, netpoll, DCB, and many switch-driver callbacks in `ds->ops`. It is the main consumer of tagger `needed_headroom`, `needed_tailroom`, `.xmit`, and protocol overhead.

Risks: large surface area and many mixed sync/async code paths. Host address syncing, standalone VLAN filtering, and bridge/LAG offload all have rollback/error handling that can leave partial state if a lower callback misbehaves. Conduit migration and LAG-conduit logic are particularly subtle because they retarget existing user ports live. MTU changes coordinate user, conduit, and CPU-port notifier state and can cascade across hardware bridges.

Study notes: read in functional slices rather than linearly: host address/VLAN sync, TX path, netdevice ops, tc offload, device creation, and notifier topology handling. This file is the operational center of DSA user-port behavior.

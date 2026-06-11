# Research: sources/bpf-next/drivers/s390/net/qeth_l2_main.c

Source group: `group-003163-b08e97f2bb8b`
Grouped report: `Docs/researches/groups/group-003163-b08e97f2bb8b_research.md`

## `sources/bpf-next/drivers/s390/net/qeth_l2_main.c`
- Purpose: implements the qeth layer-2 discipline: MAC/VLAN programming, TX header formatting, RX mode maintenance, BridgePort support, VNIC characteristics, switchdev/bridge learning_sync, async notification handling, and netdev setup/online lifecycle.
- Important symbols/configuration: exported `qeth_l2_discipline`; dual netdev op tables (`qeth_l2_iqd_netdev_ops`, `qeth_l2_osa_netdev_ops`); BridgePort command builders/callbacks; VNICC query/set helpers; `qeth_addr_change_event()` and `qeth_bridge_state_change()` for async control events.
- Dependencies: extensive reliance on `qeth_core.h` helpers for IPA command allocation/send, queueing, feature detection, recovery state, and adapter metadata; integrates with `switchdev`, bridge notifiers, CHSC PNSO operations, and workqueues.
- Integration role: this is the main L2 behavior engine, sitting between qeth core transport/QDIO handling and Linux netdevice/bridge infrastructure; sysfs code in `qeth_l2_sys.c` mostly delegates here.
- Risks: many behaviors are asynchronous and stateful (`rx_mode_work`, delayed notification workers, bridge notifier refcounting); BridgePort, VNICC, and learning_sync are explicitly mutually exclusive and gated by cached flags; notifier/work paths rely on careful refcounting and lock ordering (`sbp_lock`, RTNL, RCU, device refs).
- Study notes: three major sub-systems are intertwined here: ordinary L2 netdevice behavior, BridgePort host notification, and VNIC characteristics recovery/persistence across offline/online transitions.

# Research: sources/bpf-next/drivers/s390/net/qeth_l2_sys.c

Source group: `group-003163-b08e97f2bb8b`
Grouped report: `Docs/researches/groups/group-003163-b08e97f2bb8b_research.md`

## `sources/bpf-next/drivers/s390/net/qeth_l2_sys.c`
- Purpose: exposes layer-2-specific sysfs controls for BridgePort role/state/host notification/promiscuous reflection and VNIC characteristic booleans/timeouts.
- Important symbols/configuration: `qeth_l2_attr_groups[]` contains a bridgeport group and a `vnicc` subgroup; `qeth_l2_vnicc_sysfs_attr_to_char()` maps attribute names to VNICC bitmasks.
- Dependencies: depends on L2 helpers from `qeth_l2.h` and shared card state/locks from `qeth_core.h`; store paths commonly take `conf_mutex` and/or `sbp_lock`.
- Integration role: user-visible control plane for the L2 features implemented in `qeth_l2_main.c`.
- Risks: feature availability is dynamic and exposed as `"n/a"` strings rather than hard errors in many show paths; BridgePort and VNICC stores rely on mutual exclusion logic in `qeth_bridgeport_allowed()` and can return `-EBUSY` if the other subsystem is active.
- Study notes: bridge sysfs presents human-readable strings, while VNICC mostly uses `0/1` booleans; behavior differs between unsupported hardware and temporarily blocked configuration.

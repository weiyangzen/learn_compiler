# Research: sources/bpf-next/net/dsa/switch.c

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dsa/switch.c`
- Purpose: event-dispatch layer between DSA tree notifiers and per-switch driver callbacks, with refcounted bookkeeping for shared-port FDB/MDB/VLAN state and LAG FDBs.
- Important symbols: `dsa_switch_event`, `dsa_tree_notify`, `dsa_broadcast`, `dsa_switch_register_notifier`, plus many `dsa_switch_*` handlers and `dsa_port_do_*` helpers.
- Dependencies/integration: built around raw notifier chains in each `dsa_switch_tree`, driver ops (`port_fdb_*`, `port_mdb_*`, `port_vlan_*`, `lag_*`, bridge, MTU, tag proto), and trace hooks in `trace.h`.
- Behavior: translates `DSA_NOTIFIER_*` events into per-switch or cross-chip operations, refcounting shared CPU/DSA-port state so multiple users/paths can share hardware entries without premature deletion.
- Risks/study notes: notifier handlers frequently short-circuit on `-EOPNOTSUPP`; shared-port bookkeeping must stay balanced across add/del paths; VLAN updates with `vlan->changed` are intentionally suppressed on shared ports to avoid refcount skew.

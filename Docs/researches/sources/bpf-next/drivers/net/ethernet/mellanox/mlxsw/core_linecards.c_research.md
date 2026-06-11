# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_linecards.c

Source group: `group-002578-192f167af754`
Grouped report: `Docs/researches/groups/group-002578-192f167af754_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_linecards.c`
- Purpose: implements linecard lifecycle management: INI bundle discovery/parsing, devlink linecard operations, state transitions from hardware events, flashable device discovery, and fan-out notification to other subsystems.
- Important symbols: `struct mlxsw_linecard_ini_file` describes one binary INI image; `struct mlxsw_linecard_types_info` owns the parsed firmware bundle; `mlxsw_linecards_event_ops_register()/unregister()` provide a subscription mechanism for modules like hwmon, thermal, and minimal driver; `mlxsw_linecard_status_process()` is the core state machine.
- Configuration/protocol: INI bundle file format is documented inline with magic `"NVLCINI+"`; filenames are firmware-revision keyed via `mellanox/lc_ini_bundle_%u_%u.bin`. Timeouts and polling for state changes are controlled by `MLXSW_LINECARD_STATUS_EVENT_TO`, `MLXSW_LINECARD_INI_WAIT_RETRIES`, and `MLXSW_LINECARD_INI_WAIT_MS`.
- Dependencies: uses mlxsw register wrappers for `MDDQ`, `MDDT`, `MBCT`, `MDDC`, `MGIR`, and `MGPIR`; firmware flashing uses `mlxfw`; control plane surfacing uses `devlink`; event delivery comes from mlxsw trap listeners and IRQ handler registration.
- Integration role: central linecard coordinator. It creates devlink linecard objects, enables slot event delivery, reacts to trap/IRQ notifications, provisions/unprovisions cards, exposes type choices from the INI bundle, and notifies subscribers on active/inactive transitions.
- Risks: several paths deliberately collapse malformed or missing INI bundle handling to “provisioning unavailable” rather than hard failure, which is operationally forgiving but can mask packaging issues. The provisioning state machine mixes async events, timeout work, and direct polling; ordering bugs here would create stuck or partially visible linecards.
- Study notes: `mlxsw_linecard_device_info_update()` only exposes the first flashable device and warns once if more exist. Event subscription immediately replays current active state on register and current inactive state on unregister, which matters for consumers assuming edge-triggered semantics only.

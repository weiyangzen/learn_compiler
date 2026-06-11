# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/intf.c

Source group: `group-002550-9f3eeb7bc77a`
Grouped report: `Docs/researches/groups/group-002550-9f3eeb7bc77a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/intf.c`
- Purpose: Driver-interface registration layer for mlx4, handling auxiliary devices (`eth`/`ib`), event notifier chains, bonding-triggered rebinds, and device up/down registration.
- Important symbols/configuration: global `intf_mutex`; `mlx4_adev_init`/`cleanup`; `add_adev`/`del_adev`; `mlx4_register_auxiliary_driver`; `mlx4_do_bond`; `mlx4_register_device`/`unregister_device`; `mlx4_dispatch_event`; support probes `is_eth_supported`/`is_ib_supported`.
- Dependencies: Linux auxiliary bus, notifier chains, devlink, and mlx4 core state including `persist->interface_state`, bonding flags, and catastrophic polling helpers.
- Integration role: Converts one mlx4 PCI/core device into protocol-specific auxiliary children, lets consumers register for device events, and restarts relevant children when bonding mode changes.
- Risks: Hotplug/rebind behavior is serialized by a single global mutex; callers must respect interface-state transitions. Bonding support is gated by `MLX4_DEV_CAP_FLAG2_PORT_REMAP` and explicitly disabled for SR-IOV paths. Auxiliary device recreation drops and rebuilds protocol-facing devices, so state must be reconstructible by child drivers.
- Study notes: The file is small but important architecturally: mlx4 core is not itself the protocol device. The `rescan_drivers_locked()` path shows the lifecycle model clearly: remove unsupported children, add supported ones, and tie that to `MLX4_INTERFACE_STATE_UP`.

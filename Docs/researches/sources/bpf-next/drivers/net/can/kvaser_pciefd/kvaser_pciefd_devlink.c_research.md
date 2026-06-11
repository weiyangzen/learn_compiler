# Research: sources/bpf-next/drivers/net/can/kvaser_pciefd/kvaser_pciefd_devlink.c

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/kvaser_pciefd/kvaser_pciefd_devlink.c`
Purpose: minimal devlink integration for firmware version reporting and per-channel physical port registration. Important symbols are `kvaser_pciefd_devlink_info_get()`, `kvaser_pciefd_devlink_ops`, and the port register/unregister wrappers; dependencies are `devlink`, `netdevice`, and firmware version fields populated by core probe. Integration role: augments the core PCI driver with management-plane metadata, not data-path logic; risk is low, mainly consistency of `dev_port`/channel numbering and cleanup ordering. Study note: correlate this with `setup_board()` and `setup_can_ctrls()` in core to see where `fw_version` and `dev_port` come from.

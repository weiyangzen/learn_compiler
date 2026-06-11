# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/Kconfig

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/Kconfig`
Purpose: build configuration for mlxsw core, bus frontends, and Spectrum/minimal drivers. Important configuration: `MLXSW_CORE` selects `NET_DEVLINK`, `MLXFW`, `AUXILIARY_BUS`; optional HWMON/THERMAL; PCI/I2C bus layers; Spectrum depends on switchdev/VLAN/tunnel/PTP-related features; minimal depends on I2C. Integration role: exposes the layered architecture of switch core plus transport plus ASIC family drivers.

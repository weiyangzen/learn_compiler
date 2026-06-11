# Research: sources/bpf-next/drivers/pinctrl/microchip/pinctrl-mpfs-iomux0.c

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/microchip/pinctrl-mpfs-iomux0.c`
- Simple Polarfire SoC IOMUX0 driver: each of 14 logical pads can be routed either to MSSIO or to fabric by toggling one bit in syscon register `0x200`.
- Important symbols are `MPFS_IOMUX0_GROUP()`/`MPFS_IOMUX0_FUNCTION()`, `mpfs_iomux0_pin_groups[]`, `mpfs_iomux0_functions[]`, and `mpfs_iomux0_pinmux_set_mux()` which uses `regmap_assign_bits()` to write the shared register.
- Integration uses the parent device’s syscon regmap via `device_node_to_regmap()`. Visible bug: `mpfs_iomux0_probe()` logs an error if `device_node_to_regmap()` fails but does not return, so the driver can proceed with an `ERR_PTR` regmap.

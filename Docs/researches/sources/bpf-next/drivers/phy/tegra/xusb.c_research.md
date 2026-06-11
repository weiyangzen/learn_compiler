# Research: sources/bpf-next/drivers/phy/tegra/xusb.c

Source group: `group-002990-5c7dd2ff0b43`
Grouped report: `Docs/researches/groups/group-002990-5c7dd2ff0b43_research.md`

## `sources/bpf-next/drivers/phy/tegra/xusb.c`
Purpose: Generic Tegra XUSB pad controller core. It matches the DT compatible to a SoC descriptor, maps registers/reset/regulators, constructs pads/lanes/ports from DT, programs lane mux selections, handles USB role switch plumbing, and exposes cross-driver helper APIs.

Important symbols/configuration:
- `tegra_xusb_padctl_of_match[]` binds compatibles to SoC descriptors exported by the per-SoC files.
- Pad lifecycle: `tegra_xusb_pad_init()`, `tegra_xusb_pad_register()`, `tegra_xusb_pad_unregister()`, `tegra_xusb_setup_pads()`.
- Port lifecycle: `tegra_xusb_port_init()`, `tegra_xusb_add_*_port()`, `tegra_xusb_setup_ports()`, `tegra_xusb_port_unregister()`.
- Lane programming is centralized in `tegra_xusb_lane_program()`: optional IDDQ enable, mux write, optional IDDQ disable.
- OTG/peripheral support is implemented with `usb_role_switch`, a synthetic `usb_phy`, and `usb_phy_work` notifications.
- Exported helpers wrap SoC/lane ops: sleepwalk, wake, USB3 context save, LFPS detect, VBUS override, UTMI pad power, companion lookup, etc.

Dependencies/integration:
- Consumes the descriptor model from `xusb.h` and per-SoC files.
- Depends on standard kernel device tree, generic PHY, USB role switch, regulator bulk, reset control, and workqueue APIs.
- Backward compatibility path exists via `tegra_xusb_padctl_legacy_probe()` if the DT lacks the `pads` child.

Risks:
- `tegra_xusb_add_hsic_port()` returns early on lane-map failure without unregistering the already added device, unlike USB2/ULPI/USB3 add paths; that looks like a leak/incomplete cleanup path.
- Role-switch setup fabricates `port->dev.driver` ownership state to satisfy USB role switch expectations; comment explicitly calls this suboptimal.
- Many behaviors depend on DT structure and naming conventions (`pads`, `ports`, `lanes`, `nvidia,function`, `nvidia,usb2-companion`, `mode`, `usb-role-switch`), so misdescribed DTs fail late.

Study notes:
- This is the architectural hub. Read it first for object model and lifecycle, then per-SoC files for hardware policy.
- Key pattern: generic core owns discovery and object wiring; SoC files contribute register semantics and per-family power sequences.

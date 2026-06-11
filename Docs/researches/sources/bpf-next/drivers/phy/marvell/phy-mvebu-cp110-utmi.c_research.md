# Research: sources/bpf-next/drivers/phy/marvell/phy-mvebu-cp110-utmi.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/marvell/phy-mvebu-cp110-utmi.c`
- Purpose: CP110 UTMI PHY driver for up to two USB2 ports with shared PLL and optional device-mode muxing.
- Important symbols: `mvebu_cp110_utmi_port` stores port ID, `dr_mode`, and `swap_dx`; `mvebu_cp110_utmi_port_setup()` programs PLL, impedance, squelch, charger thresholds, and optional D+/D- swap; `SYSCON_USB_CFG_REG` controls the single device controller mux and global PLL bit.
- Dependencies/integration: syscon `"marvell,system-controller"`, MMIO UTMI resource, child nodes with `reg`, `of_usb_get_dr_mode_by_phy()`, optional `swap-dx-lanes` property, generic PHY provider.
- Risks: only one child may be peripheral; extra peripheral-mode children are silently downgraded to host with an error log; power-off walks both ports to decide whether the shared PLL can be disabled, so syscon state is a cross-port dependency.
- Study notes: power-on deliberately power-cycles the port before reconfiguration, which matters for reproducibility after bootloader setup.

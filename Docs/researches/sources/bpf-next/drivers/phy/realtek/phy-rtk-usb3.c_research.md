# Research: sources/bpf-next/drivers/phy/realtek/phy-rtk-usb3.c

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/realtek/phy-rtk-usb3.c`
- Purpose: Realtek RTD USB3 PHY driver using MDIO-like sideband accesses, SoC-specific parameter tables, optional efuse tuning, and toggle-based recalibration.
- Important symbols/config: `struct phy_cfg` holds a flat register/value table plus policy flags `do_toggle`, `do_toggle_once`, `use_default_parameter`, and `check_rx_front_end_offset`. `rtk_phy_read()/write()` talk through a single MDIO control register. `update_amplitude_control_value()` merges DT/efuse values into registers `0x20`/`0x21`.
- Dependencies/integration: generic PHY, platform MMIO, optional NVMEM cell `usb_u3_tx_lfps_swing_trim`, optional debugfs, and per-SoC config via OF match data.
- Runtime behavior: probe copies the matched config, maps the MDIO control register, reads amplitude/efuse tuning, updates the cached parameter table, and registers one PHY. `rtk_phy_init()` writes the table, performs calibration toggle(s), and for some SoCs can re-enter the toggle path after inspecting RX offset debug registers.
- Risks/study notes: `do_toggle_once` mutates the shared config’s `do_toggle` flag, so initialization changes driver state globally for later calls. Connect and disconnect both invoke the same toggle routine; the `connect` boolean is effectively unused in the visible code. As in the USB2 driver, `of_iomap()` usage is unchecked and unmanaged.

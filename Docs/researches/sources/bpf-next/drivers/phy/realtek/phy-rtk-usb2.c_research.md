# Research: sources/bpf-next/drivers/phy/realtek/phy-rtk-usb2.c

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/realtek/phy-rtk-usb2.c`
- Purpose: Realtek RTD USB2 PHY driver with multi-page vendor register access, DT/default parameter tables, efuse-based compensation, connect/disconnect toggling, and debugfs state dumps.
- Important symbols/config: `struct phy_cfg` defines default page0/page1/page2 parameter images plus policy flags such as `check_efuse`, `do_toggle`, `usb_dc_disconnect_at_page0`, and `is_double_sensitivity_mode`. `struct phy_parameter` carries per-port efuse results and DT tuning adjustments. `rtk_phy_read()/write()` implement the vendor UTMI sideband protocol through `GUSB2PHYACC0`.
- Dependencies/integration: generic PHY with `.connect/.disconnect`, platform MMIO, NVMEM cells (`usb-dc-cal`, `usb-dc-dis`), optional debugfs, and SoC-specific match data copied at probe time.
- Runtime behavior: probe copies the matched `phy_cfg`, maps sideband registers per PHY port, reads DT overrides and efuses, folds them into cached page tables, then `rtk_phy_init()` writes all configured pages and performs a toggle/recalibration sequence. Connect/disconnect call back into `do_rtk_phy_toggle()` to adjust sensitivity/driving and retrigger auto calibration.
- Risks/study notes: `parse_phy_data()` uses `of_iomap()` directly with no error checks or explicit unmap path, and adds `+ index` to the second mapping, so the register layout assumption is very specific. The driver mutates the copied `phy_cfg` and cached page arrays at runtime, which keeps stateful calibration data in a shared mutable structure. Debugfs exposes current cached-vs-readback state, which is valuable for board bring-up.

# Research: sources/bpf-next/drivers/phy/rockchip/phy-rockchip-inno-usb2.c

Source group: `group-002986-e5dc94e653f9`
Grouped report: `Docs/researches/groups/group-002986-e5dc94e653f9_research.md`

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-inno-usb2.c`
- Purpose: broad Rockchip USB2 PHY driver family for many SoCs, covering OTG/host ports, suspend/resume, 480 MHz clock export, charger detection, extcon signaling, per-port IRQs or muxed IRQs, and extensive per-SoC register maps.
- Important symbols/config: `struct rockchip_usb2phy_cfg` is the core SoC description, with `clkout_ctl`, per-port register field maps, optional tuning hook, and charger-detect wiring. `struct rockchip_usb2phy_port` carries OTG/host state machines and delayed works. `property_enable()`/`property_enabled()` abstract hiword-write GRF fields. Large config tables (`rk3036_phy_cfgs`, `rk3399_phy_cfgs`, `rk3588_phy_cfgs`, etc.) are effectively the driver’s hardware ABI.
- Dependencies/integration: uses generic PHY, extcon, power-supply charger types, reset, syscon regmaps, clocks, USB `dr_mode`, optional external extcon provider, and OF child nodes named `otg-port` / `host-port`. Also registers a `clk_usbphy_480m` clock provider.
- Risks/study notes: this file embeds multiple asynchronous state machines: OTG role handling, charger detection, and host disconnect polling. Behavior depends heavily on correct DT child layout and SoC config-table selection by `reg` value. Some ports intentionally avoid software suspend control (`phy_sus` fixed to controller-owned values), and newer SoCs add explicit disconnect IRQs, so debugging must start from the exact config table entry in use.

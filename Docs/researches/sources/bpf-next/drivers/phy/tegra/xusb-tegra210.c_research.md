# Research: sources/bpf-next/drivers/phy/tegra/xusb-tegra210.c

Source group: `group-002990-5c7dd2ff0b43`
Grouped report: `Docs/researches/groups/group-002990-5c7dd2ff0b43_research.md`

## `sources/bpf-next/drivers/phy/tegra/xusb-tegra210.c`
Purpose: Tegra210-specific XUSB padctl implementation. It sits between Tegra124 and Tegra186 in complexity: adds PMC sleepwalk integration, richer UPHY PLL bring-up for PCIe/SATA/USB3 multiplexing, fake USB3 companion handling for OTG/peripheral USB2, and suspend/resume context save.

Important symbols/configuration:
- `struct tegra210_xusb_padctl` stores fuse calibration, PMC `regmap`, and saved context.
- `tegra210_usb3_map[]` and `tegra210_usb3_lane_map()` translate between UPHY lanes and logical USB3 ports; this mapping drives wake/sleepwalk and USB3 power sequencing.
- `tegra210_pex_uphy_enable()/disable()` and `tegra210_sata_uphy_enable()/disable()` perform explicit PLL calibration/lock/RCAL sequences plus IDDQ handling.
- USB2 uses fuse tuning plus optional `usb3_port_fake` support to emulate a companion USB3 port for OTG/peripheral cases without a real companion.
- PMC-backed sleepwalk is implemented for both UTMI and HSIC using `regmap` registers obtained from the `nvidia,pmc` phandle.

Dependencies/integration:
- Uses `xusb.c` generic pad/port framework plus Tegra-specific helpers declared elsewhere: `tegra210_plle_hw_sequence_*()`, `tegra210_sata_pll_hw_*()`, `tegra_sku_info.revision`.
- Depends on an optional PMC regmap named `"usb_sleepwalk"`; without it, sleepwalk helpers return `-EOPNOTSUPP`.
- Exports `tegra210_xusb_padctl_soc` with `need_fake_usb3_port = true`, which the generic core uses to assign unused USB3 ports to certain USB2 ports.

Risks:
- `tegra210_hsic_phy_power_off()` reads `XUSB_PADCTL_HSIC_PADX_CTL0(index)` but writes the modified value to `XUSB_PADCTL_HSIC_PADX_CTL1(index)`; that looks like a real register-target bug.
- UPHY bring-up code is timing-sensitive and duplicated across PCIe and SATA flows; failures unwind partially, so sequencing bugs are hard to isolate.
- Fake USB3 port logic is subtle: USB2 power-on/off manipulates SS port mapping and ELPG state even for non-real SS companions.
- USB2 current level offset is not clamped before programming, unlike Tegra186.

Study notes:
- Best file here for studying Tegra XUSB power sequencing end-to-end: fuse calibration, PMC sleepwalk, UPHY PLL init, and suspend/resume context handling are all present.
- The PMC sleepwalk functions closely parallel Tegra186 AO sleepwalk logic, but through regmap and different register layout.

# Research: sources/bpf-next/drivers/phy/tegra/xusb-tegra124.c

Source group: `group-002990-5c7dd2ff0b43`
Grouped report: `Docs/researches/groups/group-002990-5c7dd2ff0b43_research.md`

## `sources/bpf-next/drivers/phy/tegra/xusb-tegra124.c`
Purpose: Tegra124-specific XUSB pad controller implementation. It defines SoC register layouts, fuse calibration decoding, per-pad/per-lane descriptors, PHY ops for USB2/ULPI/HSIC/PCIe/SATA, USB3 context save, and the exported `tegra124_xusb_padctl_soc` descriptor consumed by the generic core.

Important symbols/configuration:
- Large register/mask block for PADCTL, ELPG, PLL, USB2/HSIC/USB3 tuning.
- `struct tegra124_xusb_fuse_calibration` and `tegra124_xusb_padctl` store fuse-derived USB2 analog parameters.
- `tegra124_xusb_padctl_enable()/disable()` reference-count AUX mux power/clamp sequencing.
- Pad/PHY families are split cleanly: `usb2`, `ulpi`, `hsic`, `pcie`, `sata`, each with lane probe/remove ops and `phy_ops`.
- `tegra124_usb3_save_context()` captures tuned DFE/CTLE values from live hardware back into `struct tegra_xusb_usb3_port`.

Dependencies/integration:
- Relies heavily on generic helpers/types from `xusb.h`/`xusb.c`: `tegra_xusb_pad_init`, `tegra_xusb_pad_register`, `tegra_xusb_find_*_port`, lane parsing, and port release/remove helpers.
- Uses Tegra fuse API (`tegra_fuse_readl`), regulators, clocks/resets via generic kernel subsystems, and Linux generic PHY.
- Integration point is `tegra124_xusb_padctl_soc`, which declares pads, port counts, supply names, and padctl ops.

Risks:
- `tegra124_sata_phy_power_off()` appears suspicious: it uses `value |= ~XUSB_PADCTL_IOPHY_MISC_PAD_S0_CTL1_IDDQ_OVRD` and `value |= ~...IDDQ`, which sets nearly all bits rather than setting the intended bits.
- USB2 `hs_curr_level[index] + hs_curr_level_offset` is written without bounds clamping, unlike newer SoCs.
- Several port `enable/disable` hooks are stubs; real work is concentrated in PHY power ops, so sequencing assumptions live outside the port layer.
- USB3 enable path includes a TODO admitting PCIe/SATA PHY sequencing may not be ideally placed.

Study notes:
- Good baseline for older Tegra design: per-SoC code is register-centric and direct.
- Compare with Tegra210/186 to see evolution toward suspend context save, sleepwalk, and more structured UTMI handling.

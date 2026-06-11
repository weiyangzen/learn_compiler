# Research: sources/bpf-next/drivers/phy/tegra/xusb-tegra186.c

Source group: `group-002990-5c7dd2ff0b43`
Grouped report: `Docs/researches/groups/group-002990-5c7dd2ff0b43_research.md`

## `sources/bpf-next/drivers/phy/tegra/xusb-tegra186.c`
Purpose: Tegra186-family XUSB padctl driver, also reused for Tegra194/Tegra234 with SoC descriptors. It adds AO-register handling, UTMI/USB3 sleepwalk and wake support, OTG role override logic, suspend context save/restore, and per-SoC feature flags.

Important symbols/configuration:
- `struct tegra186_xusb_padctl` adds `ao_regs`, fuse calibration, UTMI tracking clock, enabled bitmap, and saved padctl context.
- UTMI sleepwalk/wake logic is implemented in `tegra186_utmi_enable/disable_phy_sleepwalk()` and `*_wake()` using AO registers.
- UTMI pad bias/tracking is centralized in `tegra186_utmi_bias_pad_power_on/off()` and `tegra186_utmi_pad_power_on/down()`.
- OTG role transitions are handled by `tegra186_xusb_padctl_vbus_override()`, `tegra186_xusb_padctl_id_override()`, and `tegra186_utmi_phy_set_mode()`.
- SoC feature flags in `tegra_xusb_padctl_soc` materially change behavior: `supports_gen2`, `poll_trk_completed`, `trk_hw_mode`, `trk_update_on_idle`, `supports_lp_cfg_en`.

Dependencies/integration:
- Depends on `xusb.h` core objects plus Tegra fuse API and an extra `"ao"` MMIO resource.
- USB2 pad probe acquires a `"trk"` clock used for UTMI bias tracking.
- `tegra186_xusb_padctl_ops` exposes suspend/resume save-restore and UTMI helpers back to the generic core.
- Same implementation body services Tegra186, Tegra194, and Tegra234 via different lane counts, supply sets, and feature flags.

Risks:
- `tegra186_usb3_pad_remove()` casts `pad` with `to_usb2_pad()` instead of `to_usb3_pad()`. `kfree()` still frees the same allocation base, but the type is clearly wrong and fragile.
- Several `phy_init/exit` and port `enable/disable` hooks are empty; important behavior is elsewhere, which increases coupling to the generic core and controller consumers.
- Role override code toggles regulator state only in certain transitions; correct behavior depends on callers using `PHY_MODE_USB_OTG` submodes consistently.

Study notes:
- This file shows the shift from older PADCTL-only logic to split PADCTL/AO domains.
- Tegra194/234 support is mostly data-driven reuse of Tegra186 logic, so the `tegra_xusb_padctl_soc` flags are key to understanding behavior differences.

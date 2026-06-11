# Research: sources/bpf-next/include/linux/phy/tegra/xusb.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phy/tegra/xusb.h`
- Purpose: NVIDIA Tegra XUSB pad controller and PHY helper interface.
- Important symbols/config: padctl lifetime APIs `tegra_xusb_padctl_get()/put()`, USB3/HSIC control hooks, UTMI pad power/reset helpers, companion-port lookup, sleepwalk/wake APIs, remote-wake query.
- Dependencies/integration: bridges XUSB consumers and Tegra padctl-specific implementation, using generic `struct phy` and `enum usb_device_speed`.
- Risks/study notes: interface is highly platform-specific and mixes controller-wide padctl operations with per-PHY operations; caller must keep port numbering and PHY identity aligned.

# Research: sources/bpf-next/drivers/phy/starfive/phy-jh7110-pcie.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/starfive/phy-jh7110-pcie.c`
- Purpose: JH7110 PCIe 2.0 PHY driver that can switch into USB3 mode when syscon resources are present.
- Important symbols: `jh7110_pcie_phy_set_mode()` switches between PCIe and USB host/device/OTG modes; `phy_usb3_mode_set()` and `phy_pcie_mode_set()` update STG/SYS syscon mux bits and PLL control; `phy_kvco_gain_set()` writes fixed KVCO tuning registers at probe.
- Dependencies/config: optional `starfive,sys-syscon` and `starfive,stg-syscon` phandle-args provide the control register offsets; one MMIO region.
- Integration role: shared PCIe/USB3 PHY abstraction for JH7110 systems where the same block is muxed.
- Risks/study notes: if syscon resources are absent, driver still probes but USB3 mode requests fail. `mode` is cached locally and defaults to zero-initialized enum value, so first explicit switch matters.

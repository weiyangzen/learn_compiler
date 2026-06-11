# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_dw_hdmi.c

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_dw_hdmi.c`
- Purpose: Meson-specific glue for Synopsys DesignWare HDMI TX. It owns MMIO access quirks, PHY programming, HPD interrupt handling, clock/reset/regulator setup, and binds the DW HDMI bridge into the Meson DRM component graph.
- Key symbols/config: `struct meson_dw_hdmi`, SoC-specific `struct meson_dw_hdmi_data`, TOP/DWC accessors (`dw_hdmi_*_read/write`), PHY callbacks in `meson_dw_hdmi_phy_ops`, IRQ handlers, `meson_dw_hdmi_init()`, and OF match table entries for `gxbb/gxl/gxm/g12a`. `meson_dw_hdmi_regmap_config` exposes DWC register access as an 8-bit regmap over 32-bit register addresses.
- Dependencies/integration: Depends on `meson_drm` state (`priv->hhi`, `priv->io_base`, `priv->venc`), reset controls, clocks, optional `hdmi` regulator, and the DW HDMI core (`dw_hdmi_probe`, PHY ops, HPD notify). Uses `meson_dw_hdmi.h` TOP register definitions plus VPU/VENC registers from `meson_registers.h`.
- Risks/study notes: Many hard-coded PHY register sequences are SoC and bandwidth specific; unsupported 2K/4K, scrambling, HDCP, and CEC are explicitly called out. TOP/DWC access sequencing relies on write-twice/read-twice quirks guarded by a global spinlock. HPD/core interrupt decoding is sparse and HDCP interrupts are ignored. Good follow-up traces are `dw_hdmi_phy_init()` and how `priv->venc.hdmi_use_enci` is set elsewhere.

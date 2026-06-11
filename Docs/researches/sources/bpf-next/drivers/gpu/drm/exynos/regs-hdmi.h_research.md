# Research: sources/bpf-next/drivers/gpu/drm/exynos/regs-hdmi.h

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-hdmi.h`
- Purpose: shared register/bitfield header for Samsung HDMI controller, timing generator, I2S audio, packet/infoframe, HDCP, PHY, and PMU/sysreg control.
- Important symbols: split base macros (`HDMI_CTRL_BASE`, `HDMI_CORE_BASE`, `HDMI_I2S_BASE`, `HDMI_TG_BASE`) plus large families for timing, infoframes, I2S channel-status, PHY control, and HDMI 1.3 vs 1.4 register differences.
- Integration role: `exynos_hdmi.c` depends heavily on this file for all MMIO programming, including mapped cross-version pseudo-register IDs resolved by `hdmi_map_reg()`.
- Risks/study notes: some symbolic names overlap across HDMI revisions, so callers must understand whether a register is directly versioned or mapped through `hdmi_reg_map`; audio and packet sections are especially easy to mis-sequence without the driver logic.

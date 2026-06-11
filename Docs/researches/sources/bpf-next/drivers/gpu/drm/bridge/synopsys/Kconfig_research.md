# Research: sources/bpf-next/drivers/gpu/drm/bridge/synopsys/Kconfig

Source group: `group-001619-5123573a3aed`
Grouped report: `Docs/researches/groups/group-001619-5123573a3aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/Kconfig`
Purpose: Kconfig definitions for Synopsys DesignWare DRM bridge components: DP, HDMI, HDMI audio/CEC subdrivers, QP HDMI, and MIPI DSI variants.

Important symbols/configuration:
- Core libraries: `DRM_DW_DP`, `DRM_DW_HDMI`, `DRM_DW_HDMI_QP`, `DRM_DW_MIPI_DSI`, `DRM_DW_MIPI_DSI2`.
- Audio subdrivers:
  - `DRM_DW_HDMI_AHB_AUDIO`
  - `DRM_DW_HDMI_I2S_AUDIO`
  - `DRM_DW_HDMI_GP_AUDIO`
- CEC subdrivers:
  - `DRM_DW_HDMI_CEC`
  - `DRM_DW_HDMI_QP_CEC`
- `select` lines show hard dependencies on DRM helpers, `REGMAP_MMIO`, MIPI DSI core, panel bridge, and ALSA/CEC subsystems.

Dependencies/integration:
- This file controls which source objects in `Makefile` are built.
- Audio subdrivers are intentionally separate so SoC/platform code can opt into only the transport it uses.

Risks:
- Several core symbols have no prompt, implying they are selected by higher-level SoC drivers rather than user-facing menu choices.
- `select` can force-enable helper subsystems; dependency auditing matters when porting configs.

Study notes:
- Good map of feature partitioning in this directory.
- QP and classic HDMI are split as separate IP families.

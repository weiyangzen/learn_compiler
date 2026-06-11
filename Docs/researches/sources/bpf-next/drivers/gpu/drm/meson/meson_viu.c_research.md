# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_viu.c

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_viu.c`
Purpose: configures the VIU scanout/color pipeline, especially OSD1 CSC/LUT state, AFBC routing, reset workarounds, and VIU init. Important symbols: matrix/LUT coefficient tables, `meson_viu_set_*matrix()`, `meson_viu_set_osd_lut()`, `meson_viu_load_matrix()`, `meson_viu_osd1_reset()`, AFBC enable/disable helpers, and `meson_viu_init()`. Dependencies/integration: writes VIU/VPP/OSD/HDR registers from `meson_registers.h`, branches on SoC compatibility via `meson_vpu_is_compatible()`, and updates `priv->viu` flags consumed by scanout logic. Risks/study notes: color conversion is table-driven with opaque fixed-point constants; G12A/GXL/GXM paths differ materially; the OSD1 reset workaround restores only selected registers then reloads matrices, so understanding what reset destroys is important.

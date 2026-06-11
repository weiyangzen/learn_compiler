# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_backlight.c

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_backlight.c`
Backlight registration and brightness control. It allocates unique `nv_backlight*` names with `ida`, supports old NV40 register-based brightness, newer NV50+ `nvif_outp_bl_get/set` paths, and eDP AUX/DPCD backlight control under DRM modeset locks; if native backlight should not be used, it falls back to ACPI video backlight registration. Dependencies span Apple GMUX, Linux backlight, DRM modeset/probe/DP helpers, NVIF output brightness methods, and ACPI policy. Risks are lock ordering in the eDP callbacks, connector-detection timing noted in the FIXME, and mixed control paths between hardware PWM/register control, DPCD AUX, and ACPI backlight fallback.

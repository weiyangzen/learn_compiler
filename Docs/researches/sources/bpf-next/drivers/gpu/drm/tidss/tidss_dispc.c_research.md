# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_dispc.c

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_dispc.c`
- Purpose: core DISPC hardware backend for TI DSS. It encodes SoC-specific feature tables (`dispc_*_feats`), register layouts, IRQ translation, video port/plane programming, scaling/CSC/gamma setup, OLDI control, runtime PM, reset, and low-level init.
- Important symbols/config: `struct dispc_device` is the private hardware state; `dispc_common_regmap` plus `tidss_*_common_regs[]` abstract per-SoC register offsets; `dispc_*_feats` describe VP/plane counts, bus types, scaling limits, gamma precision, and plane order; `dispc_color_formats[]`, `dispc_bus_formats[]`, CSC tables, and scaler coefficient selection drive format validation/programming.
- Dependencies/integration: consumes DRM state from CRTC/plane paths (`drm_crtc_state`, `drm_plane_state`), uses `tidss_scale_coefs`, IRQ packing from `tidss_irq.h`, feature declarations from `tidss_dispc.h`, register macros from `tidss_dispc_regs.h`, and is called by KMS/IRQ/PM paths in `tidss_*`. DT resources and clocks are mapped in `dispc_init()`.
- Risks/study notes: heavy SoC branching means subrevision mismatches are high-impact; several behaviors are hardcoded or documented as partial (`J721E` routing, `AM65x` OLDI assumptions, `K2G` scaling quirk, bandwidth estimate assumes `bpp = 4`); `dispc_vid_calc_scaling()` and CSC/gamma writers are the main state-to-register translation hotspots; erratum `i2000` dynamically disables YUV formats.

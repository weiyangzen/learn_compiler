# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/dfp.c

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/dfp.c`
- Purpose: NV04-era digital flat-panel encoder implementation for TMDS/LVDS, covering head binding, mode programming, DPMS, panel scaling, and optional external TMDS slave setup.
- Important symbols/configuration: `nv04_dfp_get_bound_head()`, `nv04_dfp_bind_head()`, `nv04_dfp_disable()`, `nv04_dfp_update_fp_control()`, `nv04_dfp_mode_set()`, `nv04_dfp_commit()`, `nv04_lvds_dpms()`, `nv04_tmds_dpms()`, `nv04_tmds_slave_init()`. `FP_TG_CONTROL_ON/OFF` and `is_fpc_off()` centralize flat-panel timing-generator state checks.
- Dependencies/integration: Uses DRM encoder helper hooks, `nv04_display(dev)->mode_reg.crtc_reg[]` shadow state, BIOS script helpers (`run_tmds_table`, `call_lvds_script`, `nouveau_bios_parse_lvds_table`), RAMDAC/MMIO helpers from `hw.h`, and optional I2C encoder hooks for off-chip TMDS (`sil164` path).
- Risks: Heavy chipset-specific bit-twiddling and BIOS-behavior assumptions; DPMS/reference counting via `fp_users` is easy to desync; aspect scaling relies on fixed-point math and register semantics that vary by generation; off-chip TMDS head detection is explicitly inaccurate.
- Study notes: Trace lifecycle as `create -> prepare -> mode_set -> commit -> dpms`; compare `mode_reg` shadow writes versus direct `NVWriteRAMDAC()` writes; note how LVDS and TMDS diverge mainly in scripts, dual-link detection, and slave transmitter init.

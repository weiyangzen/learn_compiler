# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce120/dce120_hwseq.c

Source group: `group-001426-2e9302b25a1e`
Grouped report: `Docs/researches/groups/group-001426-2e9302b25a1e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce120/dce120_hwseq.c`
- Purpose: DCE12 specialization layer; mostly inherits DCE11 sequencing but overrides bring-up-sensitive power gating and adds DCHUB/xGMI helpers.
- Important symbols/config:
  - `dce120_enable_display_power_gating()` is effectively disabled for bring-up and always returns `false`; the real implementation is kept under `#if 0`.
  - `dce120_update_dchub()` programs `DCHUB_FB_LOCATION` and AGP registers for `FRAME_BUFFER_MODE_ZFB_ONLY`, `MIXED_ZFB_AND_LOCAL`, and `LOCAL_ONLY`.
  - `dce121_xgmi_enabled()` reads `MC_VM_XGMI_LFB_CNTL.PF_MAX_REGION` to detect xGMI enablement.
  - `dce120_hw_sequencer_construct()` inherits DCE11, then overrides power gating, `update_dchub`, and `clear_surface_dcc_and_tiling`.
- Dependencies/integration:
  - Uses SOC15/Vega register definitions and `reg_helper.h` macros (`REG_UPDATE`, `REG_GET`), unlike older pure-DCE variants.
  - Still depends on DCE11 for nearly all commit/stream/plane logic.
- Risks:
  - Disabled power gating is a notable behavior difference; callers expecting normal power-gating success semantics may see variant-specific behavior.
  - Large chunks of prior implementation are left commented out, suggesting incomplete or intentionally bypassed support.
  - `dce120_update_dchub()` trusts firmware-set FB location in two modes and only mutates AGP windows; correctness depends on prior VBIOS initialization.
- Study notes:
  - Focus on DCHUB init and power-gating divergence; almost everything else is inherited.
  - `dce121_xgmi_enabled()` is the only obviously binary-tooling/ABI-relevant hardware capability probe in this file.

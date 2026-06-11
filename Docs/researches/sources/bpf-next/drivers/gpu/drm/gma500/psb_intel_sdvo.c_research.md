# Research: sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_sdvo.c

Source group: `group-001643-37644019d1ee`
Grouped report: `Docs/researches/groups/group-001643-37644019d1ee_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_sdvo.c`
- Purpose: SDVO encoder/connector implementation for gma500 DRM, covering SDVO command transport over I2C, mode setup, detect/get_modes, DPMS, TV/LVDS enhancement properties, and DDC proxying.
- Important symbols: `struct psb_intel_sdvo`, `struct psb_intel_sdvo_connector`, `psb_intel_sdvo_write_cmd()`, `psb_intel_sdvo_read_response()`, DTD conversion helpers, `psb_intel_sdvo_mode_fixup()/mode_set()`, `psb_intel_sdvo_detect()`, `psb_intel_sdvo_set_property()`, and init helpers for DVI/TV/VGA/LVDS outputs.
- Dependencies: Linux I2C, DRM connector/encoder helpers, EDID helpers, `psb_intel_reg.h` for MMIO bits, and `psb_intel_sdvo_regs.h` for protocol structures/opcodes. It also depends on gma/psb private helpers and BIOS-derived SDVO mappings.
- Integration role: bridges kernel DRM state to the external SDVO device protocol and then to SDVOB/SDVOC register programming; exposes legacy TV/LVDS tuning as DRM properties and uses a proxy I2C adapter to reach per-output DDC.
- Risks: command/reply handling is timing-sensitive and assumes specific packed layouts; output detection mixes EDID probing, SDVO attached-display bitmasks, and analog fallback hacks; some HDMI paths are stubbed or incomplete (`set_avi_infoframe()` always fails); property changes trigger full modesets.
- Study notes: follow the flow `init -> caps/output setup -> detect/get_modes -> mode_fixup -> mode_set -> dpms`; the DTD conversion helpers are the key translation layer between DRM modes and SDVO protocol timing blocks.

# Research: sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_lvds.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_lvds.c`
- Purpose: Oaktrail LVDS encoder/connector implementation with panel power, scaling/pfit control, configuration-mode discovery from GCT/VBT/EDID, and LVDS connector creation.
- Key symbols/config: `oaktrail_lvds_set_power()` manipulates `PP_CONTROL/PP_STATUS`; `oaktrail_lvds_mode_set()` configures LVDS port and panel fitter based on scaling property; `oaktrail_lvds_get_configuration_mode()` translates `dev_priv->gct_data.DTD` into a DRM mode; `oaktrail_lvds_init()` builds connector/encoder and probes EDID.
- Dependencies/integration/risks: depends on MID GCT data from `mid_bios.c`, fallback LPC I2C from `oaktrail_lvds_i2c.c`, and generic LVDS connector helpers from `psb_intel_lvds_*`. Study notes: connector DDC is assigned late because the code probes multiple buses; mode sourcing priority is EDID, then GCT/VBT-derived fixed mode.

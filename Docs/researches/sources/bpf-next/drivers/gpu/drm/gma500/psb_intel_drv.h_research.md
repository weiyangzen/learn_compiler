# Research: sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_drv.h

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_drv.h`
- Purpose: shared display-side type/prototype header for GMA500 Intel-style outputs, CRTCs, I2C channels, and connector/encoder wrappers.
- Key symbols/config: defines output type enums (`INTEL_OUTPUT_*`), `psb_intel_mode_device`, `gma_i2c_chan`, `gma_encoder`, `gma_connector`, `psb_intel_crtc_state`, and `gma_crtc`; also declares cross-file helpers such as LVDS, SDVO, GMBUS, DP, and CRTC init routines.
- Dependencies/integration/risks: central ABI for the display-side source files in this subset. Study note: many “generic” helpers are actually platform-sensitive through `dev_priv->ops` and `gma_crtc->clock_funcs`.

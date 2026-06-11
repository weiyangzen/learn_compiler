# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_cmm.h

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_cmm.h`
- Purpose: public DU-facing CMM API and configuration structure.
- Important symbols/configuration: `CM2_LUT_SIZE = 256`; `struct rcar_cmm_config` currently contains only LUT table input; stubbed inline helpers compile away CMM usage when `CONFIG_DRM_RCAR_CMM` is off.
- Dependencies/integration: included by DU core/CRTC code; wraps build-time optionality cleanly.
- Risks: disabled-build stubs return success for `enable/setup/disable`, so callers must not assume a real hardware side effect occurred.
- Study notes: good example of kernel optional-feature API design with `IS_ENABLED()`.

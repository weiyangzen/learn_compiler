# Research: sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_kms.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_kms.c`
Purpose: initializes DRM mode_config and the DCU display pipeline. Important symbols: `fsl_dcu_drm_mode_config_funcs` with atomic helpers and GEM fb creation, plus `fsl_dcu_drm_modeset_init()` setting size limits (`2031x2047`) and creating CRTC, encoder, and outputs. Dependencies/integration: calls `fsl_dcu_drm_crtc_create`, `fsl_dcu_drm_encoder_create`, `fsl_dcu_create_outputs`, then resets mode config and enables hotplug polling. Risks/study notes: failure path is straightforward `drm_mode_config_cleanup`; max width limit likely reflects hardware’s 1/16 horizontal encoding.

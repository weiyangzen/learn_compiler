# Research: sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_drm.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_drm.c`
Purpose: top-level platform driver for LogiCVC, handling probe/remove/shutdown, regmap setup, reserved-memory hookup, clock enablement, IRQ registration, DT config parsing, KMS object initialization, and DRM device registration. Important symbols include `logicvc_drm_probe`, `logicvc_drm_irq_handler`, `logicvc_drm_config_parse`, `logicvc_clocks_prepare`, and `logicvc_drm_caps_match`, which are the main bring-up path. Risks/study notes: capability matching is version-based and permissive, optional clocks are handled inline, and the file is the best place to study driver construction order from MMIO/IRQ to planes/CRTC/interface/mode registration.

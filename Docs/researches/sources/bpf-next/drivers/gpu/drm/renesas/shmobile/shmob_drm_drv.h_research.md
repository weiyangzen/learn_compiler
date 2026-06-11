# Research: sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_drv.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_drv.h`
- Purpose: internal SH Mobile driver state and configuration declarations.
- Important symbols: `struct shmob_drm_config` stores clock source/divider; `struct shmob_drm_device` holds MMIO, selected dot clock, interrupt state, embedded DRM device, and single CRTC/encoder/connector instances.
- Dependencies/configuration: includes platform data type `struct shmob_drm_platform_data`, reflecting legacy non-DT support.
- Integration role: central shared state for IRQ, CRTC, KMS, and probe code.
- Risks: only one CRTC/encoder/connector is modeled here, matching hardware assumptions in the visible code.
- Study notes: `lddckr` is precomputed in probe and reused later during CRTC enable.

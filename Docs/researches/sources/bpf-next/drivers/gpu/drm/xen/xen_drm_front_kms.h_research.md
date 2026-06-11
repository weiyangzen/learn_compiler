# Research: sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_kms.h

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_kms.h`
- Purpose: KMS init/fini and frame-done callback declarations.
- Important symbols: `xen_drm_front_kms_init()`, `xen_drm_front_kms_fini()`, `xen_drm_front_kms_on_frame_done()`.
- Dependencies: forward declarations only.
- Integration role: isolates KMS-specific entrypoints from frontend core/event code.
- Risks: none in the header.
- Study notes: small boundary header.

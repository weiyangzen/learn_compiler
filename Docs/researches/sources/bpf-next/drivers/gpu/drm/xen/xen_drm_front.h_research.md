# Research: sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front.h

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front.h`
- Purpose: shared frontend types and API declarations for the Xen PV DRM driver.
- Important symbols: `XEN_DRM_FRONT_WAIT_BACK_MS`; `struct xen_drm_front_info`, `struct xen_drm_front_drm_pipeline`, `struct xen_drm_front_drm_info`; cookie helpers that cast framebuffer/GEM object pointers to `u64`.
- Dependencies: DRM connector/simple-pipe types, Xen config header, and forward declarations for DRM/GEM types.
- Integration role: central contract between core, KMS, GEM, event-channel, and config files.
- Risks: cookies are raw pointer values cast to `u64`, so the protocol assumes guest-local pointer identity is stable enough for bookkeeping and never exposed as dereferenceable data to the backend.
- Study notes: file-level docs summarize two operating modes: frontend-allocated buffers vs backend-allocated buffers, with explicit security/resource caveats.

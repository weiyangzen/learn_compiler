# Research: sources/bpf-next/drivers/gpu/drm/sprd/sprd_drm.h

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/sprd/sprd_drm.h`
Purpose: minimal shared header for the Sprd DRM master. It only defines `struct sprd_drm` and extern declarations for the DPU and DSI platform drivers; integration role is lightweight cross-file plumbing. Study note: most functional state lives in component-specific headers instead.

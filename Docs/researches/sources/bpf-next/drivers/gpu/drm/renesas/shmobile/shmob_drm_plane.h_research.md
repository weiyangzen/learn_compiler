# Research: sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_plane.h

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_plane.h`
- Purpose: minimal public header exposing SH Mobile plane construction.
- Important symbol: `shmob_drm_plane_create(struct shmob_drm_device *sdev, enum drm_plane_type type, unsigned int index)`.
- Integration role: lets the rest of the SH Mobile KMS driver instantiate primary or overlay DRM planes without exposing plane internals.
- Dependencies: forward declarations for `struct drm_plane` and `struct shmob_drm_device`; actual behavior lives entirely in `shmob_drm_plane.c`.
- Risk/study note: interface is intentionally tiny, so all lifetime/state assumptions are implicit in the implementation.

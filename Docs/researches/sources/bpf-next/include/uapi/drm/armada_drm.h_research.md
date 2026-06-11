# Research: sources/bpf-next/include/uapi/drm/armada_drm.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/drm/armada_drm.h`
Purpose: compact UAPI for Armada DRM GEM object creation, mmap offset retrieval, and pwrite.

- Important symbols/config: ioctl ids `DRM_ARMADA_GEM_CREATE`, `DRM_ARMADA_GEM_MMAP`, `DRM_ARMADA_GEM_PWRITE`; helper macro `ARMADA_IOCTL`; payload structs `drm_armada_gem_create`, `drm_armada_gem_mmap`, `drm_armada_gem_pwrite`.
- Dependencies: `drm.h`.
- Integration role: minimal driver-specific extension over DRM core for BO allocation and CPU-side writes.
- Risks: small API, but pointer-like field `ptr` and 64-bit `addr/offset` must match ioctl direction and userspace expectations precisely.
- Study notes: unlike newer DRM UAPIs, this one is intentionally narrow and lacks rich feature negotiation.

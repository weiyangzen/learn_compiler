# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_ioctlP.h

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_ioctlP.h`
- Purpose: private ioctl prototype header for Armada GEM ioctls.
- Important symbols: `ARMADA_IOCTL_PROTO(name)` macro expands to `armada_<name>_ioctl(...)` declarations for `gem_create`, `gem_mmap`, `gem_pwrite`.
- Dependencies/integration: depends on DRM core types `struct drm_device` and `struct drm_file`; included by Armada sources that need ioctl declarations.
- Risks/study notes: header only exposes declarations, so behavior and ABI details are elsewhere. The trailing `P` in the filename suggests “private/internal” rather than UAPI.

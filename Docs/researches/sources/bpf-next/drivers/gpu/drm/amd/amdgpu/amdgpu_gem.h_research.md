# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gem.h

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gem.h`
- Purpose: GEM public-private interface for AMDGPU internals.
- Important symbols/config: `gem_to_amdgpu_bo()` is the key cast helper; `AMDGPU_GEM_CREATE_SETTABLE_MASK` enumerates userspace-settable create flags, including encryption, explicit sync, discardable, and cache-coherency modes.
- Integration role: declares GEM object creation, dumb-buffer helpers, timeout conversion, and the ioctl handlers implemented in `amdgpu_gem.c`.
- Risks/study notes: the settable-flag mask is part of ioctl validation logic; keeping it aligned with UAPI expectations is important.

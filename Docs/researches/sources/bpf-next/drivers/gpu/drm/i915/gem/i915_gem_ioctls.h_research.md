# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_ioctls.h

Source group: `group-001672-48e7b9760ab2`
Grouped report: `Docs/researches/groups/group-001672-48e7b9760ab2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_ioctls.h`
- Purpose: central prototypes for GEM userspace ioctls.
- Important symbols: declarations for creation, execbuffer, mmap, caching, tiling, pread/pwrite, wait, busy, userptr, throttle, etc.
- Dependencies/configuration: depends only on `drm_device`/`drm_file` forward declarations; no policy is encoded here.
- Integration role: shared ABI-facing declaration point used by GEM implementation files and ioctl registration code elsewhere.
- Risks/study notes: useful as an index of the GEM ioctl surface, but it contains no behavior or validation rules itself.

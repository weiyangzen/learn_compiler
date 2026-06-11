# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_gem.c

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem.c`
Purpose and integration: core GEM implementation for aperture accounting, object unbind, CPU/GGTT pread/pwrite ioctls, mmap-related GGTT pin helpers, madvise handling, runtime suspend cleanup, GEM init/teardown, and per-file open setup.

Important symbols/config: `i915_gem_get_aperture_ioctl()` reports GGTT space minus pinned VMAs; `i915_gem_object_unbind()` walks object VMAs with runtime PM protection and optional async/trylock/barrier behavior; `i915_gem_pread_ioctl()` and `i915_gem_pwrite_ioctl()` choose object-specific ops, shmem, or GGTT fallback paths with gen restrictions; `i915_gem_object_ggtt_pin[_ww]()` is the core GGTT pin path; `i915_gem_init()` initializes GT firmware/PAT/GGTT/engines and tolerates `-EIO` by wedging GPUs for KMS survival; `i915_gem_open()` allocates `drm_i915_file_private` plus `i915_drm_client`.

Risks and study notes: this file mixes fast paths with complex fallback behavior. Pread/pwrite are explicitly unsupported on most gen12+ platforms except Tiger Lake, and the fast GGTT write path can intentionally return `-EFAULT` to fall back. Unbind/WW logic crosses object locks, VM refs, RCU barriers, and runtime PM. Error handling in `i915_gem_init()` is intentionally nonstandard because `-EIO` means “keep display alive with wedged GPU,” not ordinary init failure.

# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_ttm_pm.c

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_ttm_pm.c`
Adds suspend/hibernate backup/restore for TTM LMEM objects by iterating region object lists. `i915_ttm_backup_region()` either evicts CPU-mappable LMEM objects back to system or creates shmem backup BOs for pinned/non-evictable ones, `i915_ttm_restore_region()` copies them back, and `i915_ttm_recover_region()` frees partially created backups after errors. Dependencies are region iteration, TTM populate/validate/copy helpers, and GEM locking; integration role is the LMEM-specific PM data preservation mechanism used from `i915_gem_pm.c`. Risks are policy-heavy flag handling (`ALLOW_GPU`, `PINNED`, `PM_EARLY`, `PM_VOLATILE`, CCS aux) and the need to preserve pinned framebuffer-related aux state.

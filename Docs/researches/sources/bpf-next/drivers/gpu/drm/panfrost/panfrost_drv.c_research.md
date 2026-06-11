# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_drv.c

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_drv.c`
- Purpose: DRM driver entry point, ioctl surface, file lifecycle, debugfs/fdinfo hooks, compatible matching, and platform-driver registration.
- Important symbols/config: implements user ABI for param queries, BO create/map/madvise/label/sync/info, job submit, JM context create/destroy; `panfrost_drm_driver` is versioned at 1.6; `dt_match` maps compatibles to `panfrost_compatible` power/quirk data; `profiling` sysfs attribute toggles per-context cycle/time accounting.
- Dependencies/integration/risks/study: integrates DRM core with GEM/MMU/JM/devfreq/shrinker; notable risks are large ioctl attack surface, careful userspace-copy and reservation locking, and mixed legacy/new features gated by `unstable_ioctls` and priority permissions.

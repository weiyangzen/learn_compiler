# Research: sources/bpf-next/drivers/gpu/drm/panthor/Kconfig

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/Kconfig`
- Purpose: Kconfig entry for the Panthor DRM driver targeting CSF-based Mali/Immortalis GPUs.
- Important configuration: `CONFIG_DRM_PANTHOR` is tristate, depends on DRM, MMU, supported CPU arches, and excludes `GENERIC_ATOMIC64`; selects devfreq, GEM shmem, GPUVM, DRM scheduler, and LPAE IOMMU pieces.
- Integration role: defines the build-time feature envelope and pulls in subsystem requirements the source files assume exist.
- Study notes: help text explicitly scopes Panthor to CSF Valhall GPUs and notes some Valhall parts remain on Panfrost.

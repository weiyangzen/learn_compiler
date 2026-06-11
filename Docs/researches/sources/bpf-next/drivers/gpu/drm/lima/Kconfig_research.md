# Research: sources/bpf-next/drivers/gpu/drm/lima/Kconfig

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/Kconfig`
Purpose: Kconfig for the Lima DRM render driver for Mali-400/450. Important configuration: depends on `DRM`, `ARM || ARM64 || COMPILE_TEST`, `MMU`, `COMMON_CLK`, `OF`; selects DRM scheduler, shmem GEM helper, and devfreq pieces. Integration role: enables a render-only DRM node with scheduling and DVFS support. Study note: selected options show the driver depends heavily on DRM scheduler plus OPP/devfreq.

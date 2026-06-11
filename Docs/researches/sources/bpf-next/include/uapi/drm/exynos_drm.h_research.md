# Research: sources/bpf-next/include/uapi/drm/exynos_drm.h

Source group: `group-003862-cf87ed4f95d5`
Grouped report: `Docs/researches/groups/group-003862-cf87ed4f95d5_research.md`

## `sources/bpf-next/include/uapi/drm/exynos_drm.h`

- Purpose: Exynos-specific DRM UAPI covering GEM objects, virtual display connection, legacy G2D acceleration, and IPP v2 image post-processing capabilities/limits/commit flows.
- Important symbols: GEM structs (`drm_exynos_gem_create`, `drm_exynos_gem_map`, `drm_exynos_gem_info`), memory/cache flags (`EXYNOS_BO_*`), G2D structs/events, IPP capability/format/limit/task enums and structs (`drm_exynos_ipp_*`), ioctl numbers, and event IDs (`DRM_EXYNOS_G2D_EVENT`, `DRM_EXYNOS_IPP_EVENT`).
- Dependencies/integration: includes `drm.h`; IPP task buffers reuse generic DRM concepts from AddFB2-style multi-plane metadata (`fourcc`, GEM ids, offsets, pitches, modifier`).
- Integration role: this is a mixed-era header: basic GEM/ioctl plumbing, older G2D command-list execution, and a newer chunk-based IPP pipeline where userspace assembles typed task records and submits them as a byte array.
- Risks: multiple subsystems share one header with different maturity levels; several APIs rely on variable-length arrays behind `__u64` pointers; task arrays are type-tagged by `id`, so malformed ordering/content can be hard to validate mentally.
- Study notes: IPP is the most structured part: discover resources, query caps/formats, query limits per `(fourcc, modifier, type)`, then build a parameter stream of `BUFFER`/`RECTANGLE`/`TRANSFORM`/`ALPHA` records for `IPP_COMMIT`.

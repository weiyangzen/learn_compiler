# Research: sources/bpf-next/include/uapi/drm/ethosu_accel.h

Source group: `group-003862-cf87ed4f95d5`
Grouped report: `Docs/researches/groups/group-003862-cf87ed4f95d5_research.md`

## `sources/bpf-next/include/uapi/drm/ethosu_accel.h`

- Purpose: DRM ioctl UAPI for Arm Ethos-U NPU acceleration: device queries, GEM-like BO creation/mapping/waiting, command stream BO creation, and job submission.
- Important symbols: ioctl ID enum `drm_ethosu_ioctl_id`, query enum `drm_ethosu_dev_query_type`, NPU info struct `drm_ethosu_npu_info`, BO structs (`drm_ethosu_bo_create`, `drm_ethosu_bo_mmap_offset`, `drm_ethosu_bo_wait`), job/submit structs (`drm_ethosu_job`, `drm_ethosu_submit`), and `DRM_IOCTL_ETHOSU_*` builders.
- Dependencies/integration: includes `drm.h`; uses DRM command numbering via `DRM_COMMAND_BASE` and `DRM_IO*` macros; BO handles and mmap-offset flow mirror common DRM GEM patterns.
- ABI traits: query API is size-negotiated (`size` plus optional `pointer`) so structs can grow compatibly; submission is array-based via `__u64` user pointers; region BO handles are capped by `ETHOSU_MAX_REGIONS`.
- Risks: comments show a few naming leftovers (`gpu_info`, `gpu_rev`) in NPU structs, so readers should trust field names/types over prose. Absolute timeout semantics in `bo_wait` and reserved-zero fields matter for compatibility.
- Study notes: understand this header as three layers: discovery (`DEV_QUERY`), memory objects, then execution (`CMDSTREAM_BO_CREATE` + `SUBMIT`).

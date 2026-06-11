# Research: sources/bpf-next/include/uapi/drm/ivpu_accel.h

Source group: `group-003863-f7347afbcaeb`
Grouped report: `Docs/researches/groups/group-003863-f7347afbcaeb_research.md`

## `sources/bpf-next/include/uapi/drm/ivpu_accel.h`
- Purpose: Intel VPU/NPU DRM uAPI for device parameter queries, GEM-like BO allocation, command submission, explicit command queues, buffer waiting, and metric streaming/profiling.
- Important symbols/configuration: ioctl IDs cover `GET_PARAM`, `BO_CREATE`, `BO_INFO`, `SUBMIT`, `BO_WAIT`, metric streamer start/stop/data/info, explicit `CMDQ_*`, and `BO_CREATE_FROM_USERPTR`; `drm_ivpu_param` exposes device/context/firmware/capability metadata via `DRM_IVPU_PARAM_*`.
- Important symbols/configuration: BO policy is encoded in `DRM_IVPU_BO_*` flags for high memory, mappability, DMA range, read-only, and cache mode; submissions use `drm_ivpu_submit` or `drm_ivpu_cmdq_submit` with buffer handle arrays and per-job priority; `drm_ivpu_cmdq_create` adds queue-level priority and `DRM_IVPU_CMDQ_FLAG_TURBO`.
- Dependencies: includes `drm.h`; all cross-ABI pointers are `__u64`; uses GEM handles and ioctl numbering in the DRM command range.
- Integration role: userspace opens the device to get an implicit context, queries hardware/firmware limits, allocates BOs or wraps user memory, submits command buffers to compute queues, waits via BO activity, and optionally collects profiling samples from metric streamer instances.
- Risks: several items are explicitly deprecated (`CONTEXT_PRIORITY`, copy engine); most flags fields are reserved/MBZ and must stay zero; userptr creation requires page alignment and is capability-gated; metric streamer uses bounded buffers and delayed reads can lose samples.
- Study notes: the design is simpler than i915 or panthor: one param struct, one BO lifecycle, one standard submit path plus an opt-in explicit command queue path. Capability probing via `DRM_IVPU_PARAM_CAPABILITIES` is central because several advanced ioctls are optional.

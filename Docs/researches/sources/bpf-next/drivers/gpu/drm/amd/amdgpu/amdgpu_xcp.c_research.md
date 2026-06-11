# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_xcp.c

Source group: `group-001332-dcbb5932e9dd`
Grouped report: `Docs/researches/groups/group-001332-dcbb5932e9dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_xcp.c`
- Purpose: manages XCP compute partitions: partition metadata, lifecycle transitions, per-partition DRM device nodes, scheduler selection, sysfs configuration/metrics, and partition-mode switching.
- Important symbols/config: transition helpers (`amdgpu_xcp_prepare_suspend/resume`, etc.); `amdgpu_xcp_init()` populates per-partition IP block masks and memory IDs; `amdgpu_xcp_switch_partition_mode()/query_partition_mode()` coordinate with backend ops; `amdgpu_xcp_select_scheds()` chooses schedulers and load-balances when a file has no fixed partition; sysfs exposes supported partition/NPS configs and per-partition metrics.
- Dependencies: DRM device registration/unplug, alternate partition driver from `../amdxcp/amdgpu_xcp_drv.h`, KFD reinit on partition switch, scheduler/ring metadata, UID helpers, and device-specific `xcp_mgr->funcs`.
- Integration role: provides the glue between hardware partitioning and user-visible render nodes/scheduling. It also tags rings with `xcp_id` and rebuilds scheduler lists after topology changes.
- Risks: heavy reliance on callback tables means behavior varies by device-specific backend; partition switching temporarily sets mode to `TRANS` and mutates sysfs-visible state under lock; device-node redirection rewires DRM internals and is sensitive to registration/unplug ordering.
- Study notes: read in three chunks: 1) partition state transitions and topology build, 2) scheduler/device-node mapping, 3) sysfs config/metrics plumbing.

# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_14.h

Source group: `group-001361-7c813125bbe8`
Grouped report: `Docs/researches/groups/group-001361-7c813125bbe8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_14.h`
Purpose: topology/constants header for UMC v8.14.

Important symbols/configuration: per-node channel count, dynamic instance count via `adev->umc.node_inst_num`, total channel calculation, per-channel offset, instance stride, and CE counter init thresholds. Exports `umc_v8_14_ras`.

Dependencies/integration: supports the v8.14 `.c` backend and version dispatch in the wider UMC code.

Risks: the dynamic instance-count macro depends on `adev` state being initialized correctly; misuse before topology setup would skew channel iteration.

Study notes: unlike earlier headers, this one encodes node-instance count as the effective UMC instance count, reflecting changed topology representation.

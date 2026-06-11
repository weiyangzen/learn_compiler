# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_socbb.h

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_socbb.h`
Purpose: defines plain data structures describing a display/SoC bounding box and per-voltage-state clock limits. Important symbols are `struct gpu_info_voltage_scaling_v1_0` and `struct gpu_info_soc_bounding_box_v1_0`. Integration role: likely used as a binary/layout contract for passing SoC bandwidth/latency capabilities, but only the schema is visible here. Study note: field names imply DCN/display-performance modeling; because there is no code, treat this as ABI-shaped metadata.

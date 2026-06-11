# Research: sources/bpf-next/drivers/gpu/drm/amd/include/kgd_pp_interface.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/kgd_pp_interface.h`
Purpose: major power-management and metrics interface header for AMDGPU/SMU interaction. It defines enums, capability/state structs, exported IP block declarations, a large `amd_pm_funcs` vtable, and many versioned metrics table layouts.

Important symbols/configuration: `enum amd_dpm_forced_level`, `enum pp_clock_type`, `enum amd_pp_sensors`, `enum PP_SMC_POWER_PROFILE`, `PP_CG_MSG_ID(...)`, sizing constants such as `NUM_JPEG_ENG`, `MAX_XCC`, `NUM_XCP`, and the very large `struct amd_pm_funcs` API surface. The `gpu_metrics_v1_x`, `v2_x`, `v3_0`, partition/baseboard/gpuboard metrics structs are the major ABI payloads.

Dependencies: relies on many forward-declared display/clock/power structs and `struct amdgpu_ip_block_version`. It is effectively shared between DRM core, display, sysfs/debugfs, SMU firmware plumbing, and telemetry consumers.

Integration role: this is the central PM/telemetry contract. It mediates clock/power controls, sensor reads, firmware tasks, BACO/reset/power profile operations, and exposes serialized metrics tables whose exact layout must match firmware and user/kernel consumers.

Risks/study notes: the main risk is binary/layout compatibility. Many structs are versioned instead of extended in place, and comments repeatedly call out alignment problems (`gpu_metrics_v1_0`, `v2_0`). Flexible-array attribute formats (`gpu_metrics_v1_9`, partition/baseboard/gpuboard `v1_1`) add parsing complexity. Constants like `NUM_JPEG_ENG` vs `NUM_JPEG_ENG_V1` materially affect array sizes and must align with the matching metrics version.

# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_xgmi.c

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_xgmi.c`
- Implements XGMI hive management, link-status helpers, sysfs exposure, topology initialization, bandwidth/hops queries, RAS/ACA error accounting, and reset-on-init behavior for multi-GPU hives.
- Important paths include `amdgpu_get_xgmi_hive()` / `amdgpu_put_xgmi_hive()`, `amdgpu_xgmi_add_device()` / `remove_device()`, `amdgpu_get_xgmi_link_status()`, `amdgpu_xgmi_get_bandwidth()`, the sysfs `xgmi_*` show functions, and the XGMI RAS hooks (`amdgpu_xgmi_ras_sw_init`, `amdgpu_xgmi_query_ras_error_count`, ACA parsers). Dependencies are broad: PSP XGMI services, reset domains, task barriers, SR-IOV checks, sysfs/kobject APIs, SMN/PCIe register access, and the RAS framework.
- Integration role: this is the runtime coordinator between per-device `adev->gmc.xgmi` state and cross-device hive behavior. Risks/study notes: `amdgpu_xgmi_set_pstate()` currently returns early with pstate switching effectively disabled; sysfs creation/removal has several partial-failure paths; legacy and v6.4+ RAS handling are split and need version-aware reading.

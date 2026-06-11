# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v13_0.c

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v13_0.c`
Purpose: SMUIO v13 function table with ROM offsets, ROM clock-gating state, die/socket/package metadata, and host-GPU XGMI topology detection.  
Important symbols/configuration: `smuio_v13_0_get_die_id()`, `get_socket_id()`, `is_host_gpu_xgmi_supported()`, `get_pkg_type()`, plus standard ROM/CG helpers; topology interpretation is based on `regSMUIO_MCM_CONFIG`.  
Dependencies/integration role: supports higher-level topology/packaging discovery and ROM access for v13-based devices.  
Risks/study notes: package-type decoding is very heuristic (`TOPOLOGY_ID` values 0x4/0xC mean CEM, else OAM), so board-specific semantics live outside this file.

# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_cgs.c

Source group: `group-001320-82d3b3aba3a6`
Grouped report: `Docs/researches/groups/group-001320-82d3b3aba3a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_cgs.c`
- Purpose: compatibility shim exposing AMDGPU services through the CGS (`cgs_device`) interface used by other AMD components.
- Important symbols/config: `struct amdgpu_cgs_device` wraps `struct cgs_device` plus `amdgpu_device *`; `amdgpu_cgs_ops` implements register access and firmware-info callbacks. `fw_type_convert` maps CGS ucode IDs to AMDGPU ucode IDs.
- Core flows: register callbacks forward to AMDGPU macros for direct and indirect spaces. `amdgpu_cgs_get_firmware_info` either serves already-loaded firmware metadata from `adev->firmware.ucode[]` or lazily requests legacy SMU firmware blobs based on ASIC/revision, filling `struct cgs_firmware_info` with pointer, size, GPU address, version, and feature version.
- Dependencies/integration: depends on `amdgpu_ucode_request`, ucode header structs, ASIC family/revision checks, firmware load type (`AMDGPU_FW_LOAD_PSP`), and many register access macros (`RREG32_PCIE`, `WREG32_SMC`, etc.).
- Risks: SMU firmware selection is a long ASIC/revision switch with many hardcoded filenames; maintenance burden is high and omissions fail at runtime. Some indirect register spaces deliberately `BUG()` on invalid enums. Audio endpoint indirect access is explicitly unimplemented and only logs an error.
- Study notes: for MEC jump tables, CGS IDs are normalized differently on VI-era hardware. The CGS layer exposes raw firmware pointers/addresses, so it is primarily an internal ABI adapter rather than a safety wrapper.

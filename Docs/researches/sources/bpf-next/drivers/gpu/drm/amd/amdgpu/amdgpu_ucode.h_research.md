# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.h

Source group: `group-001330-8827ecde63c3`
Grouped report: `Docs/researches/groups/group-001330-8827ecde63c3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.h`
- Purpose: firmware metadata/schema header for AMDGPU microcode blobs plus public firmware-loading declarations.
- Important symbols: `struct common_firmware_header` base format; versioned header structs for MC/SMC/PSP/TA/GFX/RLC/SDMA/MES/DMCU/DMCUB/IMU/VPE/UMSCH_MM/GPU_INFO; `union amdgpu_firmware_header`; `enum AMDGPU_UCODE_ID`; `struct amdgpu_firmware_info`; `struct amdgpu_firmware`.
- ABI/binary-tooling relevance: this file is the on-disk firmware schema used by the driver to parse raw binaries. Offsets, sizes, and version fields here directly govern how `amdgpu_ucode.c` slices and uploads payloads.
- Dependencies: `amdgpu_socbb.h` for GPU info bounding-box payloads, plus generic firmware/device types referenced through prototypes.
- Integration role: shared contract across all firmware-consuming IP blocks and the common ucode loader. `adev->firmware.ucode[]` is indexed by `enum AMDGPU_UCODE_ID`, so this enum is effectively the firmware inventory for the driver.
- Risks: structure versioning is dense and additive; parsers must match exact major/minor combinations. There are multiple legacy packaging formats, variable-length arrays, and subimage offsets, so bounds checking matters. Typos like `UNKOWN` in enums are harmless internally but show the header is not a polished external ABI.
- Study notes: read this together with `amdgpu_ucode_init_single_fw()` to see which fields are operationally important. `UCODE_MAX_PSP_PACKAGING` hints at header-space assumptions for PSP packaging density.

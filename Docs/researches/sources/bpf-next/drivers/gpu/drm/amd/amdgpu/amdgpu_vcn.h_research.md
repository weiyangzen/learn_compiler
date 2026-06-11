# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vcn.h

Source group: `group-001331-5709d7636169`
Grouped report: `Docs/researches/groups/group-001331-5709d7636169_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vcn.h`
- Purpose: VCN constants, queue/register macros, firmware shared-memory layouts, per-instance/per-device structures, and API declarations.
- Important symbols: decode/encode/sw-ring command opcodes; DPG indirect register access macros; shared-memory flags such as `AMDGPU_FW_SHARED_FLAG_0_UNIFIED_QUEUE`, `AMDGPU_VCN_FW_LOGGING_FLAG`, and decouple flags; `struct amdgpu_vcn_inst` with rings, BOs, DPG SRAM, fw-shared region, power/reset callbacks, and counters; `struct amdgpu_vcn` with global firmware/instance/RAS metadata.
- Dependency surface: depends on RAS types, amdgpu ring/IRQ/device types, firmware structures, and a large register-offset macro environment.
- Integration role: this header is the ABI between generic VCN policy code and per-IP-version backends; it also defines the in-memory firmware-shared structs that likely must match firmware expectations exactly.
- Risks: structure layout and flag definitions are binary-interface sensitive; the indirect DPG macros embed register-offset math and rely on surrounding variables like `adev`; duplicated flag value `1 << 11` for two SMU interface macros reflects aliasing that must be intentional.
- Study notes: the firmware-shared structs are the most ABI-relevant part here. Any field reorder or size drift would likely break firmware communication.

# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_doorbell.h

Source group: `group-001323-0134e17218b1`
Grouped report: `Docs/researches/groups/group-001323-0134e17218b1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_doorbell.h`
- Purpose: describes the doorbell aperture abstraction, kernel-reserved doorbell bookkeeping, and ASIC-specific doorbell index layouts.
- Important symbols/config: `struct amdgpu_doorbell`; `struct amdgpu_doorbell_index`; multiple enum layouts (`AMDGPU_DOORBELL_ASSIGNMENT`, `AMDGPU_VEGA20_DOORBELL_ASSIGNMENT`, `AMDGPU_NAVI10_DOORBELL_ASSIGNMENT`, `AMDGPU_DOORBELL64_ASSIGNMENT`, `AMDGPU_DOORBELL_ASSIGNMENT_LAYOUT1`, `AMDGPU_SOC_V1_0_DOORBELL_ASSIGNMENT`); read/write helpers `amdgpu_mm_rdoorbell*`, `amdgpu_mm_wdoorbell*`; init/teardown/allocation APIs.
- Dependencies: `struct amdgpu_bo`, `struct amdgpu_device`, PCI BAR-backed doorbell memory, and per-ASIC code that fills `adev->doorbell_index`.
- Integration role: this header is the contract for ring/interrupt/VCN/MES/etc. queue signaling through doorbells, and it encodes the BAR numbering schemes that later init code consumes.
- Risks: enum layouts are hardware ABI. Any mismatch between these constants and firmware/ASIC programming breaks queue signaling. The comments note 32-bit vs 64-bit indexing differences, which are easy to misuse.
- Study notes: treat this as data/ABI definition rather than logic. The key distinction is pre-Vega dword indexing vs Vega+ qword-oriented layouts.

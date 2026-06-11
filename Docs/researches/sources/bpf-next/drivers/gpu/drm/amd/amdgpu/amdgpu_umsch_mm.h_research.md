# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_umsch_mm.h

Source group: `group-001330-8827ecde63c3`
Grouped report: `Docs/researches/groups/group-001330-8827ecde63c3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_umsch_mm.h`
- Purpose: shared definitions for the multimedia UMSCH scheduler block.
- Important symbols: engine and priority enums (`UMSCH_SWIP_ENGINE_TYPE`, `UMSCH_CONTEXT_PRIORITY_LEVEL`); command/input structs for resource setup and queue add/remove; `struct amdgpu_umsch_fwlog`; `struct umsch_mm_funcs`; `struct amdgpu_umsch_mm`.
- Configuration/model: `struct amdgpu_umsch_mm` stores ring registers, firmware handles, BO-backed ucode/data/cmd/log buffers, start addresses parsed from firmware, VMID/engine masks, AGDB doorbell indices, and a hidden mutex used by inline lock helpers.
- Dependencies: common AMDGPU ring/BO/device types and version-specific backends providing the function table.
- Integration role: internal ABI between generic UMSCH-MM lifecycle code and per-version implementations. The macros `umsch_mm_*` dispatch through `funcs`, and `WREG32_SOC15_UMSCH` abstracts direct register writes vs PSP command-buffer recording.
- Risks: the register-write macro mutates `adev->umsch_mm.cmd_buf_curr_ptr` when PSP loading is active, so callers must ensure command buffer bounds/lifetime externally. Queue/resource input structs are firmware-facing and therefore sensitive to layout changes.
- Study notes: this header is the control-plane schema for firmware commands. `struct amdgpu_umsch_mm` plus `WREG32_SOC15_UMSCH` explain how the same code path supports both direct programming and PSP-mediated programming.
